# Labo 4 – Active Directory : rôles FSMO

**Auteurs :** Louis Roger, Sébastien Carlier – **Groupe 14**

> Réalisé sur l'infrastructure de l'école, dans la continuité du [labo 3](Labo-3-Active-Directory) (forêt `groupe14.lab`).

1. [Infrastructure](#1-infrastructure)
2. [Scénarios : un rôle FSMO est éteint](#2-scénarios--un-rôle-fsmo-est-éteint)
3. [Bascule de deux rôles](#3-bascule-de-deux-rôles-vers-g14-dc02)
4. [Questions](#4-questions)
5. [Procédure : transférer ou saisir un rôle FSMO](#5-procédure--transférer-ou-saisir-un-rôle-fsmo)
6. [Problèmes rencontrés](#6-problèmes-rencontrés)

## 1. Infrastructure

| VM | Nom | Domaine | IP | Rôle |
|---|---|---|---|---|
| 200 | G14-DC01 | groupe14.lab | 10.14.0.10 (VLAN 140) | DC, DNS, DHCP, catalogue global ; **les 5 rôles FSMO** au départ |
| 201 | G14-DC02 | groupe14.lab | 10.14.1.10 (VLAN 141) | ancien client du labo 3, promu DC supplémentaire, DNS, catalogue global |
| 202 | G14-DC03 | sub.groupe14.lab | 10.14.0.12 (VLAN 140) | Windows Server 2025 **Core**, DC du domaine enfant `sub` (2ᵉ domaine de la forêt) |

Le client du labo 3 (G14-CLI01) a été réutilisé, comme le permet l'énoncé. On lui donne une IP fixe, on le renomme en G14-DC02 et on le promeut contrôleur supplémentaire de `groupe14.lab`, avec DNS et catalogue global :

```powershell
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Rename-Computer -NewName G14-DC02 -DomainCredential GROUPE14\Administrator -Restart
Install-ADDSDomainController -DomainName groupe14.lab -InstallDns -Credential (Get-Credential)
```

Le deuxième domaine de la forêt est un domaine **enfant** `sub.groupe14.lab`, créé sur une nouvelle VM en Server Core (G14-DC03) :

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSDomain -NewDomainName sub -ParentDomainName groupe14.lab -DomainType ChildDomain -InstallDns -Credential Administrator@groupe14.lab
```

![Rôles au départ](images/labo4/01-fsmo-initial.png)
*Figure 1 – `netdom query fsmo` : les 5 rôles sur G14-DC01.*

![DC et GC](images/labo4/02-dc-gc.png)
*Figure 2 – Les deux DC de `groupe14.lab` sont catalogues globaux.*

![Réplication](images/labo4/03-replication-ok.png)
*Figure 3 – `repadmin /replsummary` : 0 erreur entre G14-DC01 et G14-DC02 avant les tests.*

## 2. Scénarios : un rôle FSMO est éteint

Au départ, G14-DC01 porte les 5 rôles (`netdom query fsmo`). Pour chaque scénario, on l'éteint (`qm shutdown 200`) et on fait la manipulation depuis G14-DC02 (ou G14-DC03), puis on le rallume.

### 2.1 Schema Master

**Action** : G14-DC01 éteint. Depuis G14-DC02, on ajoute un attribut au schéma (`attributeSchema` `g14TestAttribut` dans `CN=Schema,CN=Configuration`). C'est l'équivalent d'*ADSI Edit > Schema > New > Object > attributeSchema*.

```powershell
New-ADObject -Server G14-DC02 -Name g14-TestAttribut -Type attributeSchema -Path (Get-ADRootDSE).schemaNamingContext -OtherAttributes @{
  lDAPDisplayName='g14TestAttribut'; attributeId='1.2.840.113556.1.8000.2554.14.1.1'; oMSyntax=64; attributeSyntax='2.5.5.12'; isSingleValued=$true }
```

**Observation** : refus immédiat, *« A referral was returned from the server »*.

![Schéma](images/labo4/04-schema-refus.png)
*Figure 4 – Ajout d'attribut refusé.*

**Pourquoi** : chaque DC n'a qu'une copie **en lecture seule** de la partition de schéma. Seul le Schema Master peut y écrire. G14-DC02 renvoie donc vers le titulaire du rôle (*referral*), qui est injoignable. Le reste du domaine fonctionne normalement ; seules les extensions du schéma sont bloquées.

### 2.2 Domain Naming Master

**Action** : G14-DC01 éteint. Sur G14-DC03, tentative de création du domaine enfant `sub.groupe14.lab` (*Server Manager > Promote > Add a new domain to an existing forest*, ou `Install-ADDSDomain`). Le lab demande *Active Directory Domains and Trusts*, mais cette console ne crée pas de domaine : elle affiche et transfère seulement le rôle ; la création passe par la promotion d'un DC.

**Observation** : *« You cannot create a new domain at this time because the domain naming master G14-DC01.groupe14.lab is offline. »*

![Domain Naming](images/labo4/08-domain-naming-refus.png)
*Figure 5 – Création du domaine refusée.*

**Pourquoi** : ajouter un domaine, c'est créer un objet *crossRef* dans `CN=Partitions,CN=Configuration`. Pour garantir des noms uniques dans la forêt, seul le Domain Naming Master peut le faire. Une fois G14-DC01 rallumé et **après une première réplication**, la même commande réussit (voir 6).

### 2.3 RID Master

**Action** : G14-DC01 éteint. Création de 10 utilisateurs `test-rid-1` à `test-rid-10` sur G14-DC02.

**Observation** : les 10 comptes sont créés sans erreur, avec les RID 1601 à 1610. `dcdiag /test:RidManager` échoue (`DsBindWithSpnEx() failed with error 1722` : le RID Master ne répond pas).

![RID](images/labo4/05-rid-10-users.png)
*Figure 6 – 10 utilisateurs créés malgré l'absence du RID Master, mais dcdiag signale le problème.*

**Pourquoi** : le RID Master ne crée pas les objets. Il distribue aux DC des **blocs de 500 RID**. G14-DC02 utilise son bloc local ; la création échouera seulement quand ce bloc sera épuisé (après environ 500 créations, ou plus tôt s'il n'a pas pu en redemander à 50 %). Un SID = SID du domaine + RID unique : sans RID Master, plus aucune garantie d'unicité pour de nouveaux blocs.

### 2.4 PDC Emulator

**Action** : G14-DC01 éteint. Réinitialisation du mot de passe de `lroger` sur G14-DC02, puis contrôle de la propagation.

**Observation** :
- Le changement est accepté par G14-DC02 (`pwdLastSet` = 14/12 12:19:39).
- La réplication vers le PDC échoue : `repadmin /syncall` renvoie *« The RPC server is unavailable »* (1722).
- Juste après le redémarrage de G14-DC01, les deux DC ne sont pas d'accord : G14-DC01 a encore l'ancien `pwdLastSet` (13/12 17:03:18). Quelques minutes plus tard, la réplication normale a fait son travail : les deux DC affichent 12:19:39, avec G14-DC02 comme DC d'origine.

![PDC](images/labo4/06-pdc-mdp.png)
*Figure 7 – Mot de passe changé sur G14-DC02, PDC injoignable.*

![PDC après](images/labo4/07-pdc-apres-redemarrage.png)
*Figure 8 – G14-DC01 rallumé : il n'a pas encore le nouveau mot de passe.*

![PDC répliqué](images/labo4/07b-pdc-replique.png)
*Figure 9 – Après réplication : même `pwdLastSet` sur les deux DC.*

**Pourquoi** : normalement, un changement de mot de passe est envoyé **en urgence** au PDC. Quand un autre DC refuse un mot de passe, il redemande au PDC avant de répondre « mauvais mot de passe ». Sans PDC, cette synchronisation n'a pas lieu. Un utilisateur qui vient de changer son mot de passe peut être refusé par un DC qui ne l'a pas encore reçu (le nouveau mot de passe n'arrive qu'avec la réplication normale, toutes les 15 s à 15 min dans un site). Le PDC est aussi la référence pour les verrouillages de comptes et la **source de temps** du domaine.

### 2.5 Infrastructure Master

**Préparation** (G14-DC01 allumé) : `Alice Sub` est créée dans `sub.groupe14.lab`, puis ajoutée au groupe domaine local `g14-ressources` de `groupe14.lab`. Le groupe stocke une référence vers l'objet externe (SID `…-94242126-…-1103`).

**Action** : G14-DC01 (Infrastructure Master de `groupe14.lab`) éteint. Alice est déplacée de `sub.groupe14.lab` vers `GROUPE14/users`, puis on regarde l'attribut `member` du groupe (*ADSI Edit > g14-ressources > Properties > member*).

**Observation** :
- Le déplacement réussit (le RID Master de `sub` est G14-DC03, en ligne). Alice obtient un **nouveau SID** dans `groupe14.lab` (`…-1984256632-…-1613`), l'ancien est gardé dans `sIDHistory`.
- Le groupe `g14-ressources` référence **toujours l'ancien SID** (`CN=S-1-5-21-94242126-…-1103,CN=ForeignSecurityPrincipals`) : la référence n'est pas mise à jour.

![Infra avant](images/labo4/09-infra-avant.png)
*Figure 10 – Avant : Alice dans `sub`, membre de `g14-ressources`.*

![Infra après](images/labo4/10-infra-deplacement.png)
*Figure 11 – Après le déplacement, G14-DC01 éteint : nouveau SID pour Alice, le groupe pointe toujours vers l'ancien.*

Après le redémarrage de G14-DC01 et une réplication, le groupe pointe **toujours** vers l'ancien SID : la référence n'est pas corrigée.

![Infra après redémarrage](images/labo4/11-infra-apres-redemarrage.png)
*Figure 12 – G14-DC01 rallumé : la référence n'est toujours pas corrigée.*

**Pourquoi** : un groupe garde, pour un membre d'un autre domaine, une référence (DN, GUID, SID) vers un objet qui n'est pas dans sa base. C'est l'Infrastructure Master qui compare régulièrement ces références avec un catalogue global et les corrige après un renommage ou un déplacement. Sans lui, elles restent périmées : les membres apparaissent avec un ancien nom ou SID et les outils ne résolvent plus correctement le compte. Ici, l'accès reste possible grâce au `sIDHistory`. Remarque : quand **tous** les DC sont catalogues globaux (notre cas), l'Infrastructure Master n'a en fait aucun travail sur les références de domaine. Le membre stocké comme *ForeignSecurityPrincipal* n'est de toute façon jamais réécrit automatiquement : il faut le retirer et ajouter le nouvel objet.

## 3. Bascule de deux rôles vers G14-DC02

Rôles choisis : **PDC Emulator** et **RID Master** (les deux rôles de domaine les plus sollicités, qu'on garde en général ensemble), transférés de G14-DC01 vers G14-DC02. Les deux DC sont en ligne : c'est un **transfert** propre, pas une saisie.

1. Vérifier la santé et la réplication (`dcdiag`, `repadmin /replsummary` : 0 erreur).
2. Transférer :

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity G14-DC02 -OperationMasterRole PDCEmulator, RIDMaster
```

Équivalent graphique : *ADUC > clic droit sur `groupe14.lab` > Change Domain Controller > G14-DC02*, puis *clic droit > Operations Masters*, onglets **RID** et **PDC** > *Change*.

3. Vérifier :

![Transfert](images/labo4/12-transfert-pdc-rid.png)
*Figure 13 – PDC et RID Master sur G14-DC02 ; Schema, Domain Naming et Infrastructure restent sur G14-DC01.*

4. Source de temps : la GPO `G14 - NTP PDC` du labo 3 est liée à l'OU *Domain Controllers*, donc G14-DC02 (nouveau PDC) se synchronise déjà sur `be.pool.ntp.org`. Il n'y a rien d'autre à changer.

## 4. Questions

### 4.1 Impact de la perte de chaque rôle

| Rôle | Portée | Impact quand son DC est hors ligne | Urgence |
|---|---|---|---|
| **Schema Master** | forêt | Plus aucune modification du schéma : pas d'extension (Exchange, LAPS, nouvelle version d'AD), pas de montée de niveau fonctionnel. Le reste du domaine fonctionne normalement. | faible (on modifie rarement le schéma) |
| **Domain Naming Master** | forêt | Impossible d'ajouter ou de supprimer un domaine (ou une partition d'application) dans la forêt. | faible |
| **RID Master** | domaine | Les DC continuent à créer des objets avec leur pool de RID (500 par défaut). Quand un pool est épuisé, ce DC ne peut plus créer d'utilisateurs, de groupes ni d'ordinateurs. Pas d'opérations entre domaines (déplacement inter-domaines). | moyenne (dépend du rythme de création) |
| **PDC Emulator** | domaine | Effets immédiats : plus de source de temps de référence (dérive de l'heure, puis échecs Kerberos au-delà de 5 min), plus de réplication urgente des mots de passe (un mot de passe changé sur un DC peut être refusé sur un autre tant que la réplication n'est pas passée), verrouillages de comptes moins fiables, GPO éditées par défaut sur ce DC. | **haute** |
| **Infrastructure Master** | domaine | Les références vers des objets d'autres domaines (membres de groupes, *phantoms*) ne sont plus mises à jour après un renommage ou un déplacement. Sans effet si tous les DC sont catalogues globaux. | faible |

### 4.2 Stratégies pour limiter l'impact

- **Au moins deux DC par domaine**, sur des hôtes, des stockages et si possible des sites différents (ici : DC01 sur VLAN 140, DC02 sur VLAN 141).
- **Répartir les rôles** de façon réfléchie. Les deux rôles de forêt (Schema, Domain Naming) restent ensemble sur un DC du domaine racine, bien protégé. PDC et RID ensemble sur le DC le plus fiable et le mieux connecté du domaine. Infrastructure Master sur un DC qui n'est **pas** catalogue global, sauf si tous les DC le sont.
- **Tous les DC catalogues globaux et serveurs DNS** : l'Infrastructure Master n'a plus rien à faire, les ouvertures de session et la résolution de noms survivent à la perte d'un DC.
- **Surveillance** : `dcdiag`, `repadmin /replsummary`, `netdom query fsmo`, alertes sur la disponibilité de chaque titulaire de rôle.
- **Procédure documentée** de transfert (maintenance planifiée) et de saisie (panne définitive). Règle : un ancien titulaire dont le rôle a été saisi ne doit **jamais** revenir sur le réseau tel quel ; on le réinstalle ou on le nettoie (`ntdsutil metadata cleanup`).
- **Sauvegardes de l'état système** des DC (Windows Server Backup ou équivalent), restauration testée, et corbeille AD activée.
- **Source de temps** : configurer explicitement le futur PDC (GPO NTP liée à l'OU *Domain Controllers*, filtrée par WMI sur le rôle PDC) pour qu'une bascule ne casse pas l'heure du domaine.
- **Virtualisation** : ne pas mettre tous les DC sur le même hyperviseur ou le même stockage, et ne pas restaurer un DC depuis un snapshot sans VM-GenerationID (risque de *USN rollback*).

## 5. Procédure : transférer ou saisir un rôle FSMO

À destination de tout administrateur. Exemple : déplacer le rôle *PDCEmulator* de **ANCIEN-DC** vers **NOUVEAU-DC**.

### 5.1 Prérequis

1. Compte : *Domain Admins* pour les rôles de domaine (PDC, RID, Infrastructure) ; *Schema Admins* pour le Schema Master ; *Enterprise Admins* pour le Domain Naming Master.
2. Le DC de destination est un DC sain du **même domaine** (de la forêt pour les deux rôles de forêt), avec DNS. Pour l'Infrastructure Master : de préférence pas catalogue global, sauf si tous les DC le sont.
3. Vérifier la santé et la réplication avant de toucher aux rôles :

```powershell
netdom query fsmo
dcdiag /s:NOUVEAU-DC
repadmin /replsummary
repadmin /syncall NOUVEAU-DC /AdeP
```

### 5.2 Transfert (l'ancien titulaire est en ligne) – méthode recommandée

PowerShell, sur n'importe quel DC :

```powershell
# un ou plusieurs rôles : SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster, InfrastructureMaster
Move-ADDirectoryServerOperationMasterRole -Identity NOUVEAU-DC -OperationMasterRole PDCEmulator, RIDMaster
```

Équivalent graphique :

| Rôle | Console | Chemin |
|---|---|---|
| RID, PDC, Infrastructure | Active Directory Users and Computers | clic droit sur le domaine > *Change Domain Controller* (choisir NOUVEAU-DC) > clic droit > *Operations Masters* > onglet du rôle > *Change* |
| Domain Naming | Active Directory Domains and Trusts | *Change Active Directory Domain Controller* > clic droit > *Operations Master* > *Change* |
| Schema | Active Directory Schema (`regsvr32 schmmgmt.dll`, puis MMC) | *Change Active Directory Domain Controller* > *Operations Master* > *Change* |

Avec `ntdsutil` : `ntdsutil "roles" "connections" "connect to server NOUVEAU-DC" q "transfer pdc" q q`.

### 5.3 Saisie (l'ancien titulaire est mort définitivement)

À faire seulement si l'ancien DC ne reviendra pas :

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity NOUVEAU-DC -OperationMasterRole PDCEmulator -Force
```

Ensuite : nettoyer les métadonnées de l'ancien DC (*ADUC > Domain Controllers > Delete*, ou `ntdsutil metadata cleanup`) et ne jamais le reconnecter sans l'avoir réinstallé.

### 5.4 Après la bascule

1. Vérifier : `netdom query fsmo`, puis `dcdiag /test:KnowsOfRoleHolders` et `dcdiag /test:RidManager`.
2. Si le PDC a changé : configurer la source NTP externe sur le nouveau PDC et remettre l'ancien en hiérarchie de domaine.

```powershell
# sur le nouveau PDC
w32tm /config /manualpeerlist:"0.be.pool.ntp.org,0x8 1.be.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
# sur l'ancien
w32tm /config /syncfromflags:domhier /reliable:no /update
```

3. Mettre à jour la documentation (tableau des rôles) et la supervision.

## 6. Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| G14-DC02 bloqué sur le logo Windows au redémarrage, puis mode de récupération | En rejoignant le domaine, Windows Server 2025 active la sécurité basée sur la virtualisation (VBS / Credential Guard). L'hyperviseur Hyper-V ne démarre pas en virtualisation imbriquée à 3 niveaux (Windows dans Proxmox dans Proxmox) | Type de CPU de la VM passé de `host` à `x86-64-v2-AES` (les extensions de virtualisation ne sont plus exposées, VBS ne démarre plus) ; idem pour G14-DC03 |
| Pas d'agent QEMU sur G14-DC03 | Pilote `vioserial` absent après l'installation | `virtio-win-guest-tools.exe` |
| G14-DC03 en adresse 169.254.x.x | Ancienne route par défaut qui empêchait de poser l'IP fixe | Suppression des routes puis `New-NetIPAddress` |
| `Install-ADDSDomain` : *You must supply a DNS resolvable domain name to which this user account belongs* | Compte donné sous forme NetBIOS (`GROUPE14\Administrator`) | Forme DNS : `Administrator@groupe14.lab` |
| Création du domaine enfant : erreur 8610, *could not create the object CN=SUB,CN=Partitions* juste après le redémarrage de G14-DC01 | Un DC qui porte des rôles FSMO ne les assure qu'après une première réplication réussie avec un partenaire depuis son démarrage | `repadmin /syncall`, attendre, relancer |
| Déplacement inter-domaines : *No credentials are available in the security package* | `Move-ADObject` passe par les AD Web Services du DC source : double saut, les identifiants ne peuvent pas être délégués | Déplacement LDAP direct (`[ADSI]...MoveTo()`, comme la console ADUC) dans une session Kerberos du compte administrateur |
| Hyperviseur saturé (3 VM Windows à 200 % CPU), commandes de l'agent en *timeout* | 3 contrôleurs Windows en virtualisation imbriquée sur un seul nœud | Debian déplacée sur hyps1402, patience |
