# Labo 3 – Active Directory

**Auteurs :** Louis Roger, Sébastien Carlier – **Groupe 2** – 29 novembre 2026

> Réalisé sur la réplique locale des labos 1 et 2 (VMware Workstation). Les VM Windows tournent sur hyps0201.

1. [État de l'infrastructure](#1-état-de-linfrastructure)
2. [Procédures](#2-procédures)
3. [Problèmes rencontrés](#3-problèmes-rencontrés)
4. [Questions](#4-questions)

## 1. État de l'infrastructure

![Schéma réseau](images/labo3/00-schema-reseau.png)
*Figure 1 – Les deux VM Windows dans deux sous-réseaux, routés par pfSense.*

### Découpage du supernet 10.2.0.0/16

| Réseau | VLAN | Usage | Passerelle (pfSense) | DHCP |
|---|---|---|---|---|
| 10.2.0.0/24 | 20 | serveurs | 10.2.0.254 | DC, étendue 10.2.0.100 – 200 |
| 10.2.1.0/24 | 21 | clients | 10.2.1.254 | DC via relais pfSense, étendue 10.2.1.100 – 200 |

### Machines

| VM | Nom | Réseau | IP | Rôle |
|---|---|---|---|---|
| 200 | G2-DC01 | VLAN 20 | 10.2.0.10 (fixe) | contrôleur de domaine, DNS, DHCP, fichiers |
| 201 | G2-CLI01 | VLAN 21 | 10.2.1.100 (DHCP) | poste client, membre du domaine |

Windows Server 2025 Standard (Desktop Experience), 2 vCPU, 4 Go de RAM, disque de 40 Go en VirtIO SCSI, carte VirtIO.

### Domaine

| Élément | Valeur |
|---|---|
| Domaine / NetBIOS | `groupe2.lab` / `GROUPE2` |
| Niveau forêt et domaine | Windows Server 2025 |
| Rôles FSMO | les 5 sur G2-DC01 |
| OU | `GROUPE2` > `users`, `Groups`, `Computers` |
| Utilisateur | Louis Roger (`lroger`), dans `GROUPE2/users` |
| Groupe | `students` (sécurité, global), dans `GROUPE2/Groups`, contient `lroger` |

![Server Manager](images/labo3/01-server-manager.png)
*Figure 2 – Rôles installés sur G2-DC01.*

### GPO

| GPO | Liée à | Contenu |
|---|---|---|
| Default Domain Policy | domaine | complexité, 10 caractères min., historique 5, expiration 90 jours |
| G2 - NTP Domaine | domaine | membres : synchro sur la hiérarchie du domaine (NT5DS) |
| G2 - NTP PDC | OU Domain Controllers | DC : synchro sur `0/1.be.pool.ntp.org`, serveur NTP actif |
| G2 - RDP students | OU GROUPE2/Computers | RDP activé, pare-feu ouvert, `students` dans « Remote Desktop Users » |

![GPMC](images/labo3/08-gpmc-liens.png)
*Figure 3 – Liens des GPO dans la console Group Policy Management.*

## 2. Procédures

### 2.1 Stockage

Le ZFS du labo 1 est vidé puis supprimé. Les deux disques de 20 Go étant trop petits pour Windows, un disque de 160 Go est ajouté à hyps0201 et sert de stockage Directory.

```bash
qm disk move 100 virtio0 san-lvm --delete 1          # vider le ZFS
pvesm remove zfsvms && zpool destroy zfsvms
pvesh create /nodes/hyps0201/disks/directory --device /dev/sdd --name stockage --filesystem ext4 --add_storage 0
pvesm add dir stockage --path /mnt/pve/stockage --content iso,images,import --nodes hyps0201 --is_mountpoint 1
```

Équivalent GUI : *Nœud > Disks > Directory > Create* (sans « Add Storage »), puis *Datacenter > Storage > Add > Directory* avec le contenu « ISO image ».

![Stockage](images/labo3/02-proxmox-stockage.jpg)
*Figure 4 – Stockage `stockage` (Directory) au niveau Datacenter.*

ISO déposées dans `stockage` : Windows Server 2025 (évaluation) et `virtio-win.iso`.

### 2.2 Second sous-réseau sur pfSense

VLAN 21 sur l'interface stuVmNet, interface `CLIENTS21` en 10.2.1.254/24, règle *pass any/any* (*Interfaces > Assignments > VLANs*, puis *Firewall > Rules*).

### 2.3 VM Windows

```bash
qm create 200 --name G2-DC01 --ostype win11 --machine q35 --cpu host --cores 2 --memory 4096 \
  --scsihw virtio-scsi-single --scsi0 stockage:40 --net0 virtio,bridge=vmNet,tag=20,firewall=0 \
  --ide2 stockage:iso/WindowsServer2025-eval-en.iso,media=cdrom --sata0 stockage:iso/virtio-win.iso,media=cdrom
# VM 201 G2-CLI01 identique avec tag=21
```

Windows n'a pas de pilote VirtIO : à l'installation, *Load driver* > `vioscsi\2k25\amd64` sur l'ISO virtio. Après l'installation, installer `NetKVM\2k25\amd64` (carte réseau) et `virtio-win-guest-tools.exe` (agent QEMU).

### 2.4 Configuration du contrôleur de domaine

Dans l'ordre (le nom et l'IP doivent être fixés **avant** la promotion) :

```powershell
Rename-Computer -NewName G2-DC01 -Restart
Set-TimeZone -Id "Romance Standard Time"
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.2.0.10 -PrefixLength 24 -DefaultGateway 10.2.0.254
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.2.0.254
Install-WindowsFeature AD-Domain-Services, DNS, DHCP, FS-FileServer -IncludeManagementTools
Install-ADDSForest -DomainName groupe2.lab -DomainNetbiosName GROUPE2 -InstallDns   # demande le mot de passe DSRM, redémarre
```

GUI : *Server Manager > Manage > Add Roles and Features*, puis *Promote this server to a domain controller* > *Add a new forest*.

Vérification :

```powershell
dcdiag
dcdiag /test:DNS
```

Tous les tests passent, sauf `SystemLog` et `DFSREvent` (voir [3](#3-problèmes-rencontrés)). `dcdiag /test:DNS` : `passed test DNS`.

Le DC est l'émulateur PDC, donc la source de temps du domaine : il doit se synchroniser sur une source externe.

```powershell
w32tm /config /manualpeerlist:"0.be.pool.ntp.org,0x8 1.be.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
```

### 2.5 DHCP

```powershell
Add-DhcpServerInDC -DnsName G2-DC01.groupe2.lab -IPAddress 10.2.0.10
Set-DhcpServerv4OptionValue -DnsServer 10.2.0.10 -DnsDomain groupe2.lab
Add-DhcpServerv4Scope -Name "Serveurs VLAN 20" -StartRange 10.2.0.100 -EndRange 10.2.0.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 10.2.0.0 -Router 10.2.0.254
Add-DhcpServerv4Scope -Name "Clients VLAN 21" -StartRange 10.2.1.100 -EndRange 10.2.1.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 10.2.1.0 -Router 10.2.1.254
```

Le client est dans un autre sous-réseau : le broadcast DHCP ne traverse pas le routeur. Sur pfSense, on coupe le serveur DHCP et on active le relais (*Services > DHCP Relay*, interface CLIENTS21, destination 10.2.0.10).

![Baux DHCP](images/labo3/06-dhcp-baux-clients.png)
*Figure 5 – Bail du client distribué par le DC à travers le relais.*

### 2.6 OU, utilisateur et groupe (ADUC)

*Tools > Active Directory Users and Computers*, clic droit sur le domaine > *New > Organizational Unit*.

```powershell
New-ADOrganizationalUnit GROUPE2 -Path "DC=groupe2,DC=lab"
"users","Groups","Computers" | ForEach-Object { New-ADOrganizationalUnit $_ -Path "OU=GROUPE2,DC=groupe2,DC=lab" }
New-ADGroup students -GroupCategory Security -GroupScope Global -Path "OU=Groups,OU=GROUPE2,DC=groupe2,DC=lab"
New-ADUser "Louis Roger" -SamAccountName lroger -UserPrincipalName lroger@groupe2.lab -Path "OU=users,OU=GROUPE2,DC=groupe2,DC=lab" -AccountPassword (Read-Host -AsSecureString) -Enabled $true
Add-ADGroupMember students -Members lroger
```

![ADUC users](images/labo3/03-aduc-users.png)
*Figure 6 – Utilisateur Louis Roger dans GROUPE2/users.*

![ADUC groups](images/labo3/04-aduc-groups.png)
*Figure 7 – Groupe students dans GROUPE2/Groups.*

### 2.7 Poste client

1. DNS du client = 10.2.0.10 (fourni par le DHCP du DC). Sans ça, le client ne trouve pas le domaine.
2. Jonction : *System > Rename this PC (advanced) > Change > Domain : groupe2.lab*, avec un compte du domaine, puis redémarrage (`Add-Computer -DomainName groupe2.lab -Restart`).
3. Le compte machine apparaît dans le conteneur `Computers` ; on le déplace dans l'OU :

```powershell
Move-ADObject (Get-ADComputer G2-CLI01) -TargetPath "OU=Computers,OU=GROUPE2,DC=groupe2,DC=lab"
```

![ADUC computers](images/labo3/05-aduc-computers.png)
*Figure 8 – G2-CLI01 dans GROUPE2/Computers.*

4. Connexion sur G2-CLI01 avec `GROUPE2\lroger` (*Other user*) : OK.

![Session lroger](images/labo3/07-client-session-lroger.png)
*Figure 9 – Session lroger sur G2-CLI01, membre de students.*

### 2.8 GPO

*Tools > Group Policy Management*, clic droit sur le domaine ou l'OU > *Create a GPO in this domain, and Link it here*.

**Mots de passe** – *Default Domain Policy > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy*. La stratégie de mot de passe des comptes du domaine n'est prise en compte qu'au niveau du domaine.

```powershell
Set-ADDefaultDomainPasswordPolicy groupe2.lab -ComplexityEnabled $true -MinPasswordLength 10 -PasswordHistoryCount 5 -MaxPasswordAge 90.00:00:00
```

**NTP** – *Computer Configuration > Policies > Administrative Templates > System > Windows Time Service > Time Providers* :
- « G2 - NTP Domaine » (domaine) : *Configure Windows NTP Client*, Type = `NT5DS` ;
- « G2 - NTP PDC » (OU Domain Controllers) : Type = `NTP`, NtpServer = `0.be.pool.ntp.org,0x8 1.be.pool.ntp.org,0x8`, *Enable Windows NTP Server*.

**RDP pour students** – GPO « G2 - RDP students » liée à `GROUPE2/Computers` :
- *Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections > Allow users to connect remotely* : Enabled ;
- *Network > Network Connections > Windows Defender Firewall > Domain Profile > Allow inbound Remote Desktop exceptions* : Enabled ;
- *Windows Settings > Security Settings > Restricted Groups* : groupe `students`, « This group is a member of » = `Remote Desktop Users`.

Vérification sur le client après `gpupdate /force` :

```text
gpresult /r /scope computer   -> G2 - RDP students, Default Domain Policy, G2 - NTP Domaine
Get-LocalGroupMember -SID S-1-5-32-555   -> GROUPE2\students
w32tm /query /source          -> G2-DC01.groupe2.lab
Test-NetConnection 10.2.1.100 -Port 3389 (depuis le DC) -> True
```

## 3. Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| Création des OU `users` et `Computers` refusée : « name that is already in use » | Les conteneurs par défaut `CN=Users` et `CN=Computers` portent déjà ces noms à la racine | OU parente `GROUPE2` contenant `users`, `Groups`, `Computers` |
| Pas de disque ni de réseau à l'installation de Windows | Pas de pilote VirtIO natif | Charger `vioscsi` puis `NetKVM` depuis l'ISO virtio |
| `dcdiag` : `SystemLog` et `DFSREvent` en échec | Erreurs enregistrées pendant le redémarrage de promotion | Normal juste après la promotion, disparaît après 24 h sans erreur |
| Mot de passe de l'utilisateur refusé alors qu'il est complexe | La complexité interdit le nom du compte ou une partie du nom complet (« louis », « roger ») | Choisir un mot de passe sans ces chaînes |
| Restricted Groups : risque de vider le groupe | La ligne `students__Members =` (vide) impose une liste de membres vide | Utiliser seulement « This group is a member of » |
| Le client n'obtient pas d'IP du DC | Le broadcast DHCP ne passe pas d'un VLAN à l'autre | Relais DHCP sur pfSense (et DHCP de pfSense désactivé) |

## 4. Questions

**1. FSMO**

*Flexible Single Master Operations*. AD est multi-maître : tous les DC peuvent modifier l'annuaire. Certaines opérations doivent pourtant rester uniques et sont confiées à un seul DC, le maître d'opérations :
- pour la forêt : **Schema Master** (modifications du schéma) et **Domain Naming Master** (ajout ou suppression de domaines) ;
- pour chaque domaine : **RID Master** (distribue les blocs de RID qui forment les SID), **PDC Emulator** (changements de mot de passe, référence de temps, édition des GPO) et **Infrastructure Master** (références vers les objets d'autres domaines).

Ici, G2-DC01 détient les 5 rôles, attribués automatiquement au premier DC de la forêt.

**2. GPO**

Une *Group Policy Object* est un ensemble de paramètres (registre, sécurité, scripts, logiciels…) stocké dans AD et dans SYSVOL, et appliqué automatiquement aux ordinateurs et utilisateurs du site, du domaine ou de l'OU auxquels elle est liée. Elle permet de configurer de façon centralisée et uniforme tous les postes, au lieu de le faire machine par machine. L'ordre d'application est : local, site, domaine, OU, la dernière appliquée l'emportant.

**3. Groupes**

- **Sécurité** : possède un SID, sert à attribuer des droits et des permissions (et peut aussi servir de liste de distribution).
- **Distribution** : sans SID, uniquement pour la messagerie (envoyer un mail à tous les membres) ; on ne peut pas lui donner de droits.

Étendues d'un groupe de sécurité :
- **Domain local** : peut contenir des comptes et groupes de toute la forêt, mais ne donne des droits que sur les ressources de son propre domaine ;
- **Global** : ne contient que des comptes et groupes de son domaine, mais peut recevoir des droits dans tous les domaines de la forêt ;
- **Universal** : membres et droits dans toute la forêt, mais répliqué dans le catalogue global, donc plus coûteux.

Règle d'usage (AGDLP) : les utilisateurs dans des groupes globaux, les groupes globaux dans des groupes de domaine local, et les droits donnés aux groupes de domaine local.
