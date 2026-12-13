# Labo 3 – Active Directory

**Auteurs :** Louis Roger, Sébastien Carlier – **Groupe 14**

> Réalisé sur l'infrastructure de l'école, dans la continuité des [labo 1](Labo-1-Discovery) et [labo 2](Labo-2-Clustering-Proxmox). Les VM Windows tournent sur hyps1401 (`cluster-14`) et leurs disques sont sur le SAN (`san-lvm`).

1. [État de l'infrastructure](#1-état-de-linfrastructure)
2. [Procédures](#2-procédures)
3. [Problèmes rencontrés](#3-problèmes-rencontrés)
4. [Questions](#4-questions)

## 1. État de l'infrastructure

### Découpage du supernet 10.14.0.0/16

| Réseau | VLAN | Usage | Passerelle (pfSense) | DHCP |
|---|---|---|---|---|
| 10.14.0.0/24 | 140 | serveurs + VM Debian | 10.14.0.254 (`OPT2`) | DC, étendue 10.14.0.150 – 200 |
| 10.14.1.0/24 | 141 | postes clients | 10.14.1.254 (`CLIENTS141`) | DC via le relais DHCP de pfSense, étendue 10.14.1.100 – 200 |

### Machines

| VM | Nom | Réseau | IP | Rôle |
|---|---|---|---|---|
| 200 | G14-DC01 | VLAN 140 | 10.14.0.10 (fixe) | contrôleur de domaine, DNS, DHCP, partage de fichiers |
| 201 | G14-CLI01 | VLAN 141 | 10.14.1.100 (DHCP) | poste client, membre du domaine |

Windows Server 2025 Standard (Desktop Experience, évaluation), 2 vCPU, 4 Go de RAM, disque de 40 Go en VirtIO SCSI sur `san-lvm`, carte réseau VirtIO.

### Domaine

| Élément | Valeur |
|---|---|
| Domaine / NetBIOS | `groupe14.lab` / `GROUPE14` |
| Niveau forêt et domaine | Windows Server 2025 |
| Rôles FSMO | les 5 sur G14-DC01 |
| OU | `GROUPE14` > `users`, `Groups`, `Computers` |
| Utilisateur | Louis Roger (`lroger`), dans `GROUPE14/users` |
| Groupe | `students` (sécurité, global), dans `GROUPE14/Groups`, contient `lroger` |
| Partage | `\\G14-DC01\Partage` (students : modification) |

### GPO

| GPO | Liée à | Contenu |
|---|---|---|
| Default Domain Policy | domaine | complexité activée, 10 caractères min., historique 5, expiration 90 jours |
| G14 - NTP Domaine | domaine | toutes les machines se synchronisent sur la hiérarchie du domaine (NT5DS) |
| G14 - NTP PDC | OU Domain Controllers | le DC (émulateur PDC) se synchronise sur `0/1.be.pool.ntp.org` et sert le temps |
| G14 - RDP students | OU GROUPE14/Computers | RDP activé, pare-feu ouvert (TCP 3389), `students` dans « Remote Desktop Users » |

## 2. Procédures

### 2.1 Stockage

Comme demandé : on vide le stockage ZFS du labo 1, on le supprime, puis on crée un stockage Directory.

```bash
qm disk move 100 virtio0 san-lvm --delete 1          # vider le ZFS (VM 100 -> SAN)
pvesm remove zfsvm && zpool destroy zfsvm
for n in hyps1401 hyps1402; do                        # Directory sur chaque hyperviseur
  pvesh create /nodes/$n/disks/directory --device /dev/vdb --name stockage --filesystem ext4 --add_storage 0
done
pvesm add dir stockage --path /mnt/pve/stockage --is_mountpoint 1 --content iso,images,import   # niveau Datacenter
```

Équivalent GUI : *Nœud > Disks > ZFS > Destroy*, *Nœud > Disks > Directory > Create* (sans « Add Storage »), puis *Datacenter > Storage > Add > Directory* avec le contenu « ISO image ».

ISO téléchargées directement dans `stockage` (*Download from URL*) : Windows Server 2025 (évaluation, 6 Go) et `virtio-win.iso`.

### 2.2 Second sous-réseau sur pfSense

VLAN 141 sur `vtnet2` (stuVmNet), interface `CLIENTS141` en 10.14.1.254/24 et règle *pass any/any* (*Interfaces > Assignments > VLANs*, *Interface Assignments*, *Firewall > Rules*).

Le client étant dans un autre sous-réseau que le DC, son broadcast DHCP ne traverse pas le routeur. On coupe donc le serveur DHCP de pfSense et on active le **relais** : *Services > DHCP Relay*, interface `CLIENTS141`, serveur 10.14.0.10. Le processus tourne ensuite comme `dhcrelay -id vtnet2.141 -iu vtnet2.140 10.14.0.10`.

### 2.3 VM Windows

```bash
qm create 200 --name G14-DC01 --ostype win11 --cpu host --cores 2 --memory 4096 \
  --scsihw virtio-scsi-single --scsi0 san-lvm:40 --net0 virtio,bridge=vmNet,tag=140,firewall=0 --agent 1 \
  --ide0 stockage:iso/WindowsServer2025-eval-en.iso,media=cdrom --ide2 stockage:iso/virtio-win.iso,media=cdrom
# VM 201 G14-CLI01 identique, avec tag=141
```

Windows n'a pas les pilotes VirtIO : on les fournit pendant l'installation (*Load driver* > `vioscsi\2k25\amd64` pour le disque, `NetKVM\2k25\amd64` pour la carte réseau). Après l'installation, `virtio-win-guest-tools.exe` installe le reste des pilotes et l'agent QEMU.

L'installation a été automatisée avec un fichier `autounattend.xml` sur une petite ISO : langue, pilotes VirtIO, partitionnement, édition *Standard (Desktop Experience)*, nom de la machine, fuseau horaire *Romance Standard Time* (Bruxelles).

### 2.4 Contrôleur de domaine

Dans l'ordre (le nom et l'IP doivent être fixés **avant** la promotion) :

```powershell
# nom (G14-DC01) et fuseau horaire fixés à l'installation
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.14.0.10 -PrefixLength 24 -DefaultGateway 10.14.0.254
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.14.0.254
Install-WindowsFeature AD-Domain-Services, DNS, DHCP, FS-FileServer -IncludeManagementTools
Install-ADDSForest -DomainName groupe14.lab -DomainNetbiosName GROUPE14 -InstallDns    # redémarre
```

GUI : *Server Manager > Manage > Add Roles and Features*, puis *Promote this server to a domain controller* > *Add a new forest*.

Après le redémarrage :

```powershell
Set-DnsClientServerAddress -InterfaceAlias LAN-VLAN140 -ServerAddresses 10.14.0.10, 127.0.0.1
Add-DnsServerForwarder -IPAddress 10.14.0.254                      # Internet via pfSense
Add-DnsServerPrimaryZone -NetworkId 10.14.0.0/24 -ReplicationScope Domain   # zones inverses
Add-DnsServerPrimaryZone -NetworkId 10.14.1.0/24 -ReplicationScope Domain
```

Le mot de passe DSRM (demandé par `Install-ADDSForest`) est ensuite aligné sur celui du compte Administrator du domaine : `ntdsutil "set dsrm password" "sync from domain account Administrator" q q`.

Vérification : `dcdiag` et `dcdiag /test:DNS`. Tous les tests passent, sauf `DFSREvent` et `SystemLog`. Ces deux tests lisent les journaux et y trouvent les erreurs normales du premier démarrage juste après la promotion (DFSR et DNS pas encore prêts). `dcdiag /test:DNS` : `passed test DNS`.

![dcdiag](images/labo3/02-dcdiag.png)
*Figure 1 – Résultats de `dcdiag` et `dcdiag /test:DNS`.*

![Forêt](images/labo3/01-foret.png)
*Figure 2 – Forêt au niveau Windows Server 2025, maîtres de schéma et d'attribution de noms sur G14-DC01.*

### 2.5 DHCP

```powershell
Add-DhcpServerInDC -DnsName G14-DC01.groupe14.lab -IPAddress 10.14.0.10
Set-DhcpServerv4OptionValue -DnsServer 10.14.0.10 -DnsDomain groupe14.lab
Add-DhcpServerv4Scope -Name "Serveurs VLAN 140" -StartRange 10.14.0.150 -EndRange 10.14.0.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 10.14.0.0 -Router 10.14.0.254
Add-DhcpServerv4Scope -Name "Clients VLAN 141" -StartRange 10.14.1.100 -EndRange 10.14.1.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 10.14.1.0 -Router 10.14.1.254
```

L'étendue du VLAN 140 commence à .150 pour ne pas reprendre les adresses déjà données aux VM Debian par pfSense.

### 2.6 OU, utilisateur et groupe (ADUC)

*Tools > Active Directory Users and Computers*, clic droit sur le domaine > *New > Organizational Unit*.

```powershell
New-ADOrganizationalUnit GROUPE14 -Path "DC=groupe14,DC=lab"
"users","Groups","Computers" | ForEach-Object { New-ADOrganizationalUnit $_ -Path "OU=GROUPE14,DC=groupe14,DC=lab" }
New-ADGroup students -GroupCategory Security -GroupScope Global -Path "OU=Groups,OU=GROUPE14,DC=groupe14,DC=lab"
New-ADUser "Louis Roger" -GivenName Louis -Surname Roger -SamAccountName lroger -UserPrincipalName lroger@groupe14.lab `
  -Path "OU=users,OU=GROUPE14,DC=groupe14,DC=lab" -AccountPassword (Read-Host -AsSecureString) -Enabled $true
Add-ADGroupMember students -Members lroger
```

![OU et utilisateur](images/labo3/03-ou-utilisateur.png)
*Figure 3 – OU créées et compte `lroger`, membre de `students`.*

### 2.7 Poste client

Le client reçoit son adresse du DC à travers le relais pfSense, avec le DC comme serveur DNS. Il rejoint ensuite le domaine `groupe14.lab` (*System > Rename this PC (advanced) > Domain*, ou `Add-Computer`), puis on le déplace de *CN=Computers* vers l'OU `Computers` :

```powershell
Move-ADObject (Get-ADComputer G14-CLI01) -TargetPath "OU=Computers,OU=GROUPE14,DC=groupe14,DC=lab"
```

Ici, la jonction a été faite hors ligne (*offline domain join*), sans saisir d'identifiants sur le client : `djoin /provision /domain groupe14.lab /machine G14-CLI01 /savefile odj.txt` sur le DC, puis `djoin /requestodj /loadfile odj.txt /windowspath C:\Windows /localos` sur le client, et un redémarrage. Le compte ordinateur arrive dans *CN=Computers*, puis on le déplace dans l'OU.

Vérifications sur le client : domaine `groupe14.lab`, canal sécurisé OK (`nltest /sc_query`), GPO reçues (`gpresult /r`).

![Bail DHCP](images/labo3/04-bail-dhcp-relais.png)
*Figure 4 – Bail 10.14.1.100 donné par le DC au client à travers le relais pfSense.*

![Client dans le domaine](images/labo3/06-client-domaine-gpo.png)
*Figure 5 – G14-CLI01 dans l'OU Computers, canal sécurisé vers G14-DC01, GPO appliquées.*

Connexion avec le compte du domaine : *Ctrl+Alt+Del*, `GROUPE14\lroger` et son mot de passe. La session s'ouvre (`quser` : `lroger` sur la console).

![Session lroger](images/labo3/07-session-lroger-rdp.png)
*Figure 6 – Session de `lroger` ouverte sur G14-CLI01. `GROUPE14\students` est dans « Remote Desktop Users » (GPO).*

![Bureau](images/labo3/08-bureau-lroger-client.png)
*Figure 7 – Bureau de `lroger` sur G14-CLI01.*

### 2.8 GPO

*Tools > Group Policy Management*.

- **NTP** : l'émulateur PDC est la source de temps du domaine. La GPO `G14 - NTP PDC` (sur l'OU Domain Controllers) lui fait suivre `be.pool.ntp.org` (*Computer Configuration > Administrative Templates > System > Windows Time Service > Time Providers* : *Configure Windows NTP Client* en type NTP, *Enable Windows NTP Server*). La GPO `G14 - NTP Domaine` (sur le domaine) met toutes les autres machines en NT5DS (hiérarchie du domaine).
- **Mots de passe** : *Default Domain Policy > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy* : complexité activée, longueur minimale 10, historique 5, durée de vie max. 90 jours. La stratégie de mot de passe des comptes du domaine ne s'applique que depuis une GPO liée **au domaine**.
- **RDP pour students** (`G14 - RDP students`, liée à l'OU `GROUPE14/Computers`) :
  - *Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections* : *Allow users to connect remotely* = Enabled.
  - *Windows Defender Firewall with Advanced Security* : règle entrante TCP 3389.
  - *Restricted Groups* : `GROUPE14\students` membre de *Remote Desktop Users*.

![GPO](images/labo3/05-gpo.png)
*Figure 8 – Liens des GPO (domaine, Domain Controllers, Computers), stratégie de mot de passe effective et source NTP du DC (`1.be.pool.ntp.org`).*

## 3. Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| Pas de clone ni d'ISO possible sur le ZFS de 16 Go | Le stockage du labo 1 est trop petit pour les ISO Windows | Comme le demande l'énoncé : ZFS supprimé, Directory `stockage` ; disques des VM Windows sur le SAN (`san-lvm`) |
| `An attempt was made to add an object to the directory with a name that is already in use` en créant les OU `users` et `Computers` à la racine | Les conteneurs par défaut `CN=Users` et `CN=Computers` portent déjà ces noms (le nom doit être unique sous un même parent, quel que soit le type d'objet) | OU parente `GROUPE14` qui contient `users`, `Groups`, `Computers` |
| Agent QEMU absent après l'installation | Le pilote `vioserial` (canal de l'agent) n'est pas installé par Windows | Installer `virtio-win-guest-tools.exe` (tous les pilotes VirtIO et l'agent) |
| Fenêtre « Send diagnostic data to Microsoft » bloquante à la première ouverture de session | Écran de confidentialité de Windows Server 2025 | Choix « Required only » (données minimales) |
| Le client ne reçoit pas d'adresse | Le broadcast DHCP ne traverse pas le routeur entre VLAN 141 et VLAN 140 | Relais DHCP sur pfSense vers 10.14.0.10 (le serveur DHCP de pfSense doit être coupé pour activer le relais) |
| `Move-ADObject : Cannot convert 'System.Object[]'` | DN passé sans guillemets : PowerShell découpe aux virgules | Mettre le DN entre guillemets |

## 4. Questions

### 4.1 Que signifie « FSMO » ?

**Flexible Single Master Operation**. Dans AD, la plupart des modifications peuvent être faites sur n'importe quel contrôleur de domaine (réplication multi-maître). Certaines opérations, elles, ne supportent pas les conflits : un seul DC à la fois en a la charge (un « rôle » ou « maître d'opération »). Il y a 5 rôles :

| Rôle | Portée | Utilité |
|---|---|---|
| Schema Master | forêt | seul DC qui peut modifier le schéma (classes et attributs) |
| Domain Naming Master | forêt | ajout et suppression de domaines dans la forêt |
| RID Master | domaine | distribue aux DC des blocs de RID pour créer des SID uniques |
| PDC Emulator | domaine | référence pour les mots de passe et les verrouillages, source de temps du domaine, GPO éditées par défaut sur lui |
| Infrastructure Master | domaine | tient à jour les références vers des objets d'autres domaines |

« Flexible » parce qu'un rôle peut être transféré (`Move-ADDirectoryServerOperationMasterRole`) ou, si son DC est mort, saisi (`-Force`) par un autre DC. Ici, les 5 rôles sont sur G14-DC01 (`netdom query fsmo`).

### 4.2 Qu'est-ce qu'une GPO ? À quoi sert-elle ?

Une **Group Policy Object** est un ensemble de paramètres de configuration stocké dans AD (objet `groupPolicyContainer`) et dans SYSVOL (fichiers de la GPO). On la lie à un site, au domaine ou à une OU. Les ordinateurs et utilisateurs qui s'y trouvent l'appliquent au démarrage, à l'ouverture de session, puis toutes les 90 minutes environ (`gpupdate /force` pour forcer).

Elle sert à **centraliser et uniformiser** la configuration du parc : sécurité (mots de passe, verrouillage, droits), paramètres Windows (registre, pare-feu, RDP, NTP), scripts, déploiement de logiciels, lecteurs réseau, etc. Ordre d'application : local, site, domaine, OU (LSDOU) ; la dernière appliquée l'emporte, sauf *Enforced* / *Block Inheritance*.

### 4.3 Groupe de sécurité vs groupe de distribution ; étendues

- **Groupe de sécurité** : il a un SID. On peut donc lui donner des droits et des permissions (ACL sur des fichiers, droits d'ouverture de session, délégation AD, filtrage de GPO). Il peut aussi servir de liste de diffusion.
- **Groupe de distribution** : il n'a pas de SID utilisable pour la sécurité. Il sert uniquement de liste de diffusion e-mail (Exchange) et ne peut pas recevoir de permissions.

Étendues d'un groupe de sécurité :

| Étendue | Membres possibles | Utilisable pour des permissions |
|---|---|---|
| **Domain Local** | comptes et groupes de n'importe quel domaine (approuvé), groupes universels, autres domain local du même domaine | seulement dans son propre domaine |
| **Global** | comptes et groupes globaux de son propre domaine | dans tous les domaines de la forêt (et domaines approuvés) |
| **Universal** | comptes, groupes globaux et universels de toute la forêt | partout dans la forêt ; sa liste de membres est répliquée dans le catalogue global |

Bonne pratique AGDLP : comptes → groupes **G**lobaux (par rôle, comme `students`) → groupes **D**omain **L**ocal (par ressource) → **P**ermissions.
