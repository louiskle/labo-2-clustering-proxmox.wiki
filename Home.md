# Labo 2 – Clustering Proxmox et SAN

**Auteurs :** Louis Roger, Sébastien Carlier – **Groupe 2** – 8 novembre 2026

> Réalisé sur une réplique locale de l'infrastructure (VMware Workstation). Différences avec l'énoncé : la passerelle de stuMgm est notre pfSense (172.31.80.202), et le SAN de l'école est remplacé par une VM `san0201` (cible iSCSI `targetcli`).

1. [État de l'infrastructure](#1-état-de-linfrastructure)
2. [Procédures](#2-procédures)
3. [Problèmes rencontrés](#3-problèmes-rencontrés)

## 1. État de l'infrastructure

![Schéma réseau](images/labo2/00-schema-reseau.png)
*Figure 1 – Schéma réseau du groupe 2.*

### Adressage

| Machine | stuMgm | stuMig | stuSan | stuVmNet (VLAN 20) |
|---|---|---|---|---|
| fwns0201 (pfSense) | 172.31.80.202 | – | – | 10.2.0.254 |
| hyps0201 | 172.31.80.2 | 10.250.1.2 | 10.250.0.2 | – |
| hyps0202 | 172.31.80.102 | 10.250.1.102 | 10.250.0.102 | – |
| san0201 | 172.31.80.201 | – | 10.250.0.201 | – |
| VM 100 `debian` | – | – | – | 10.2.0.100 (DHCP) |
| VM 101 `debian2` | – | – | – | 10.2.0.101 (DHCP) |

### Interfaces des hyperviseurs

| Nœud | Interface | MAC | Bridge | Réseau |
|---|---|---|---|---|
| hyps0201 | nic0 | 00:50:56:05:02:01 | vmbr0 | stuMgm |
| hyps0201 | nic1 | 00:50:56:05:02:02 | vmNet | stuVmNet |
| hyps0201 | nic2 | 00:50:56:05:02:03 | migration | stuMig |
| hyps0201 | nic3 | 00:50:56:05:02:04 | san (MTU 9000) | stuSan |
| hyps0202 | nic0 | 00:50:56:05:03:01 | vmbr0 | stuMgm |
| hyps0202 | nic1 | 00:50:56:05:03:02 | vmNet | stuVmNet |
| hyps0202 | nic2 | 00:50:56:05:03:03 | migration | stuMig |
| hyps0202 | nic3 | 00:50:56:05:03:04 | san (MTU 9000) | stuSan |

![Réseau de hyps0202](images/labo2/01-reseau-hyps0202.jpg)
*Figure 2 – Bridges de hyps0202.*

### Cluster et stockage

- Cluster `cluster-2`, 2 nœuds, corosync et migrations sur stuMig (10.250.1.0/24).
- `san-iscsi` : cible `iqn.2026-11.be.ephec.lab:san-g02` sur 10.250.0.201.
- `san-lvm` : LVM partagé (VG `vg-g02`) sur ce LUN, disponible sur les deux nœuds.
- `zfsvms` : pool ZFS local de hyps0201 (labo 1), limité à ce nœud.

![Cluster](images/labo2/02-cluster.jpg)
*Figure 3 – Nœuds du cluster.*

![Stockage](images/labo2/03-stockage.jpg)
*Figure 4 – Stockages du datacenter.*

## 2. Procédures

### 2.1 Second hyperviseur

Installation identique au labo 1, avec l'IP sur l'interface de **stuMgm** : `hyps0202.lab.ephec-ti.be`, 172.31.80.102/24, passerelle et DNS 172.31.80.202.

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

*Nœud > System > Network > Create > Linux Bridge*, puis *Apply Configuration*.

| Bridge | Port | hyps0201 | hyps0202 | Option |
|---|---|---|---|---|
| san | nic3 | 10.250.0.2/24 | 10.250.0.102/24 | MTU 9000 |
| migration | nic2 | 10.250.1.2/24 | 10.250.1.102/24 | – |
| vmNet | nic1 | – | – | VLAN aware |

```bash
pvesh create /nodes/hyps0202/network --iface vmNet --type bridge --bridge_ports nic1 --bridge_vlan_aware 1 --autostart 1
pvesh create /nodes/hyps0202/network --iface migration --type bridge --bridge_ports nic2 --cidr 10.250.1.102/24 --autostart 1
pvesh set    /nodes/hyps0202/network/nic3 --type eth --mtu 9000 --autostart 1
pvesh create /nodes/hyps0202/network --iface san --type bridge --bridge_ports nic3 --cidr 10.250.0.102/24 --mtu 9000 --autostart 1
pvesh set    /nodes/hyps0202/network
```

- Le MTU 9000 se met sur le bridge **et** sur nic3, sinon le bridge reste à 1500.
- Les noms des bridges doivent être identiques sur les deux nœuds pour pouvoir migrer une VM.

Test : `ping -M do -s 8972 10.250.0.102` (8972 + 28 octets d'en-têtes = 9000, sans fragmentation).

### 2.4 Cluster

Un cluster ne se renomme pas et ne se supprime pas : vérifier le nom et le lien avant de valider.

Sur hyps0201 : *Datacenter > Cluster > Create Cluster*, nom `cluster-2`, Link 0 = 10.250.1.2.

```bash
pvecm create cluster-2 --link0 10.250.1.2
```

Sur hyps0202 (aucune VM dessus) : *Join Cluster* avec la *Join Information* de hyps0201, Link 0 = 10.250.1.102.

```bash
pvecm add 10.250.1.2 --link0 10.250.1.102 --use_ssh
pvecm status        # Nodes: 2, Quorate: Yes
```

### 2.5 Réseau de migration

*Datacenter > Options > Migration Settings* :

```bash
pvesh set /cluster/options --migration "type=secure,network=10.250.1.0/24"
```

![Options de migration](images/labo2/04-options-migration.jpg)
*Figure 5 – Migration Settings.*

### 2.6 iSCSI et LVM partagé

*Datacenter > Storage > Add > iSCSI* (portal 10.250.0.201, cible du groupe, Nodes : All), puis *Add > LVM* (base : le LUN, VG `vg-g02`, **Shared** coché).

```bash
pvesm add iscsi san-iscsi --portal 10.250.0.201 --target iqn.2026-11.be.ephec.lab:san-g02 --content none
pvesm list san-iscsi
pvesm add lvm san-lvm --vgname vg-g02 --shared 1 --content images,rootdir \
  --base san-iscsi:0.0.0.scsi-36001405f739dfb209f545a6ad0f9bfeb
pvesm set zfsvms --nodes hyps0201
```

Avec *Shared*, Proxmox sait que les deux nœuds voient le même VG : le disque n'est pas recopié lors d'une migration.

### 2.7 Seconde VM et migration

```bash
qm clone 100 101 --name debian-test2 --full 1 --storage zfsvms
qm set 101 --net0 virtio,bridge=vmNet,firewall=0,tag=20
```

Sur le clone, changer `/etc/hostname` et vider `/etc/machine-id`, sinon pfSense donne la même IP aux deux VM.

Migration : *clic droit sur la VM > Migrate*, cible `hyps0202`, stockage cible **`san-lvm`**.

```bash
qm migrate 101 hyps0202 --online --with-local-disks --targetstorage san-lvm
```

![Migration en cours](images/labo2/05-migration-en-cours.jpg)
*Figure 6 – Migration de la VM 101.*

Résultats :

- Ping entre les VM avant la migration : 0 % de perte.
- Migration terminée en 47 s. Un ping continu a perdu 3 paquets (environ 3 s) au moment de la bascule.
- Ping entre les VM après la migration : 0 % de perte, Internet OK depuis `debian2`.

![Après migration](images/labo2/06-apres-migration.jpg)
*Figure 7 – VM 100 sur hyps0201, VM 101 sur hyps0202.*

## 3. Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| `content type 'iso' is not available on storage 'san-lvm'` à la migration | ISO d'installation encore montée, sur `local` (non partagé) | `qm set 101 --ide2 none,media=cdrom` |
| `zfsvms` « disabled » sur hyps0202 | Le pool n'existe que sur hyps0201 | Limiter le stockage à hyps0201 |
| `iscsiadm: No records found` à l'ajout iSCSI | Première découverte de la cible | Rien à faire, la connexion suit |
| `Permission denied` en écrivant `authorized_keys` juste après `pvecm create` | `/etc/pve` redémarre quelques secondes | Attendre puis relancer |
