# Labo 2 – Clustering Proxmox et SAN

**Auteurs :** Louis Roger, Sébastien Carlier – **Groupe 14**

> Réalisé sur l'infrastructure de l'école (VM 4141 `hyps1401`, 4142 `hyps1402` et 4143 `fwns1401` sur le nœud `hyp-03`). Suite du [labo 1](Labo-1-Discovery).

1. [État de l'infrastructure](#1-état-de-linfrastructure)
2. [Procédures](#2-procédures)
3. [Problèmes rencontrés](#3-problèmes-rencontrés)

## 1. État de l'infrastructure

### Adressage

| Machine | stuMgm | stuMig | stuSan | stuVmNet (VLAN 140) |
|---|---|---|---|---|
| fwns1401 (pfSense) | 172.31.80.214 | – | – | 10.14.0.254 |
| hyps1401 | 172.31.80.14 | 10.250.1.14 | 10.250.0.14 | – |
| hyps1402 | 172.31.80.114 | 10.250.1.114 | 10.250.0.114 | – |
| SAN (TrueNAS de l'école) | – | – | 10.250.0.203 | – |
| VM 100 `debian14` | – | – | – | 10.14.0.101 (DHCP) |
| VM 101 `debian14b` | – | – | – | 10.14.0.102 (DHCP) |

### Interfaces des hyperviseurs

| Nœud | Interface | MAC | Bridge | Réseau |
|---|---|---|---|---|
| hyps1401 | nic0 | BC:24:11:9F:B2:7B | vmbr0 | stuMgm |
| hyps1401 | nic1 | BC:24:11:6E:FA:69 | vmNet (VLAN aware) | stuVmNet |
| hyps1401 | nic2 | BC:24:11:91:8A:66 | migration | stuMig |
| hyps1401 | nic3 | BC:24:11:05:92:AA | san (MTU 9000) | stuSan |
| hyps1402 | nic0 | BC:24:11:12:A1:46 | vmbr0 | stuMgm |
| hyps1402 | nic1 | BC:24:11:B0:A1:D3 | vmNet (VLAN aware) | stuVmNet |
| hyps1402 | nic2 | BC:24:11:56:4D:C5 | migration | stuMig |
| hyps1402 | nic3 | BC:24:11:D9:23:B4 | san (MTU 9000) | stuSan |

Les MAC viennent de l'onglet *Hardware* des VM sur le Proxmox de l'école. Elles ont été comparées à `ip -br link` sur chaque hyperviseur pour faire le lien carte ↔ réseau.

![Réseau de hyps1402](images/labo2/02-reseau-hyps1402.png)
*Figure 1 – Bridges de hyps1402 (`ip -br addr`).*

### Cluster et stockage

- Cluster **`cluster-14`**, 2 nœuds, corosync (link 0) et migrations sur le réseau `migration` (10.250.1.0/24).
- `san-iscsi` : cible `iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group14` sur le portail 10.250.0.203, LUN de 500 Go.
- `san-lvm` : LVM **partagé** (VG `vg14`) sur ce LUN, disponible sur les deux nœuds.
- `zfsvm` : pool ZFS local de hyps1401 (labo 1), limité à ce nœud.

## 2. Procédures

### 2.1 Second hyperviseur

Installation identique au labo 1 (VM 4142, disque `vda` de 8 Go), avec l'IP sur l'interface de **stuMgm** (`nic0`, BC:24:11:12:A1:46) : `hyps1402.lab.ephec-ti.be`, 172.31.80.114/24, passerelle et DNS 172.31.80.254.

### 2.2 Dépôts sans abonnement (les deux nœuds)

```bash
echo "Enabled: false" >> /etc/apt/sources.list.d/pve-enterprise.sources
echo "Enabled: false" >> /etc/apt/sources.list.d/ceph.sources
cat > /etc/apt/sources.list.d/proxmox.sources <<EOF
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
apt update
```

### 2.3 Bridges (les deux nœuds)

*Nœud > System > Network > Create > Linux Bridge*, puis *Apply Configuration*. En ligne de commande (X = 14 sur hyps1401, 114 sur hyps1402) :

| Bridge | Port | hyps1401 | hyps1402 | Option |
|---|---|---|---|---|
| san | nic3 | 10.250.0.14/24 | 10.250.0.114/24 | MTU 9000 |
| migration | nic2 | 10.250.1.14/24 | 10.250.1.114/24 | – |
| vmNet | nic1 | – | – | VLAN aware |

```bash
N=$(hostname)
pvesh delete /nodes/$N/network/vmnets          # bridge du labo 1, remplacé par vmNet
pvesh set    /nodes/$N/network/nic3 --type eth --mtu 9000
pvesh create /nodes/$N/network --iface vmNet --type bridge --bridge_ports nic1 --bridge_vlan_aware 1 --autostart 1
pvesh create /nodes/$N/network --iface migration --type bridge --bridge_ports nic2 --cidr 10.250.1.X/24 --autostart 1
pvesh create /nodes/$N/network --iface san --type bridge --bridge_ports nic3 --cidr 10.250.0.X/24 --mtu 9000 --autostart 1
pvesh set    /nodes/$N/network               # Apply Configuration
```

- Les VM du labo 1 ont été déplacées de `vmnets` vers `vmNet` (`qm set 100 --net0 virtio=…,bridge=vmNet,tag=140,firewall=0`).
- Le MTU 9000 se met sur le bridge **et** sur nic3, sinon le bridge reste à 1500.
- Les bridges doivent porter le même nom sur les deux nœuds pour qu'une VM puisse migrer.

Test des jumbo frames : `ping -M do -s 8972 10.250.0.203` (8972 + 28 octets d'en-têtes = 9000, sans fragmentation).

![Jumbo frames](images/labo2/01-jumbo-frames.png)
*Figure 2 – Ping de 9000 octets vers le SAN, sans fragmentation.*

### 2.4 Cluster

Un cluster ne se renomme pas et ne se supprime pas : vérifier le nom et le lien avant de valider.

Sur hyps1401 (le nœud qui a déjà des VM) : *Datacenter > Cluster > Create Cluster*, nom `cluster-14`, Link 0 = `migration` (10.250.1.14).

```bash
pvecm create cluster-14 --link0 10.250.1.14
```

Sur hyps1402 : *Join Cluster* avec la *Join Information* de hyps1401, Link 0 = 10.250.1.114. En ligne de commande, on contacte hyps1401 par son IP de gestion (voir problème 3.3), mais corosync utilise bien le réseau `migration` :

```bash
pvecm add 172.31.80.14 --link0 10.250.1.114
pvecm status        # Nodes: 2, Quorate: Yes
```

![Ajout de hyps1402](images/labo2/03-join-cluster.png)
*Figure 3 – hyps1402 rejoint `cluster-14`.*

### 2.5 Réseau de migration

*Datacenter > Options > Migration Settings* : type `secure`, réseau 10.250.1.0/24.

```bash
pvesh set /cluster/options --migration "network=10.250.1.0/24,type=secure"
```

### 2.6 iSCSI et LVM partagé

*Datacenter > Storage > Add > iSCSI* : portail **10.250.0.203** (nos hyperviseurs tournent sur `hyp-03`), cible `…:group14`, Nodes : All. La découverte montre les cibles des groupes 11 à 15 : on choisit uniquement la nôtre.

*Datacenter > Storage > Add > LVM* : base = le LUN de 500 Go de `san-iscsi`, VG `vg14`, **Shared** coché, Nodes : All.

```bash
pvesm add iscsi san-iscsi --portal 10.250.0.203 \
  --target iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group14 --content none
pvesm list san-iscsi
pvesm add lvm san-lvm --vgname vg14 --shared 1 --content images,rootdir \
  --base san-iscsi:0.0.0.scsi-36589cfc000000d369b8721f03cc3456c
```

![SAN](images/labo2/04-san-lvm.png)
*Figure 4 – VG `vg14` créé sur le LUN, stockages actifs.*

Avec *Shared*, Proxmox sait que les deux nœuds voient le même VG : un disque déjà sur `san-lvm` n'est pas recopié lors d'une migration.

### 2.7 Seconde VM et migration

La seconde Debian est un clone complet de la première, renommé `debian14b`. Elle reçoit sa propre adresse par DHCP (10.14.0.102).

```bash
qm clone 100 101 --name debian14b --full
qm guest exec 101 -- hostnamectl set-hostname debian14b
```

Ping entre les deux VM avant la migration : 3/3.

![Cluster et ping avant](images/labo2/05-cluster-ping-avant.png)
*Figure 5 – 2 nœuds dans le cluster, réseau de migration, IP des deux VM et ping entre elles.*

Migration : *clic droit sur la VM 101 > Migrate*, cible `hyps1402`, stockage cible **`san-lvm`**.

```bash
qm set 101 --ide2 none,media=cdrom        # voir problème 3.4
qm migrate 101 hyps1402 --online --with-local-disks --targetstorage san-lvm
```

![Migration et ping après](images/labo2/06-migration-ping-apres.png)
*Figure 6 – Migration à chaud terminée en 22 s. Après la migration, debian14 joint toujours debian14b et Internet.*

![VM 101 sur hyps1402](images/labo2/07-vm101-sur-hyps1402.png)
*Figure 7 – `debian14b` tourne sur hyps1402, son disque est sur `san-lvm` (LV `vm-101-disk-0` dans `vg14`).*

## 3. Problèmes rencontrés

### 3.1 Clone impossible : pool ZFS plein

`qm clone` → `zfs error: cannot create 'zfsvm/vm-101-disk-0': out of space`. Le pool fait 16 Go (miroir de deux disques de 16 Go), et Proxmox réserve par défaut la taille entière de chaque zvol (8 Go). Solution : provisionnement fin.

```bash
pvesm set zfsvm --sparse 1
zfs set refreservation=none zfsvm/vm-100-disk-0
```

### 3.2 Bridge `vmnets` du labo 1

Le labo 2 impose un bridge `vmNet` sur la carte stuVmNet. Comme `nic1` était déjà utilisée par `vmnets`, on a supprimé `vmnets`, créé `vmNet`, puis rebranché les VM dessus.

### 3.3 `hostname verification failed` en rejoignant le cluster

`pvecm add 10.250.1.14` → `500 Can't connect to 10.250.1.14:8006 (hostname verification failed)`. Le certificat de hyps1401 ne contient que son nom et son IP de gestion. Solution : rejoindre via 172.31.80.14 tout en gardant `--link0 10.250.1.114`. On aurait aussi pu passer l'empreinte avec `--fingerprint`.

### 3.4 Migration refusée à cause de l'ISO

`content type 'iso' is not available on storage 'san-lvm'` : l'ISO d'installation Debian était encore montée, depuis `local`, qui n'existe pas sur l'autre nœud. Solution : éjecter le CD (`qm set 101 --ide2 none,media=cdrom`).
