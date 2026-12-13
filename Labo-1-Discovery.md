# Labo 1 – Discovery : pfSense, Proxmox VE et première VM

**Auteurs :** Louis Roger, Sébastien Carlier – **Groupe 14**

> Réalisé sur l'infrastructure de l'école (cluster `hyp-01` … `hyp-06`, utilisateur `stu14@pve`). Nos trois VM sont sur le nœud `hyp-03` : 4141 `hyps1401`, 4142 `hyps1402` (labo 2) et 4143 `fwns1401`.

1. [État de l'infrastructure](#1-état-de-linfrastructure)
2. [Procédures](#2-procédures)
3. [Problèmes rencontrés](#3-problèmes-rencontrés)

## 1. État de l'infrastructure

### Adressage

| Machine | Rôle | stuWan | stuMgm | stuVmNet (VLAN 140) |
|---|---|---|---|---|
| fwns1401 | pfSense 2.9.0 | 172.31.90.14/24 (gw 172.31.90.254) | 172.31.80.214/24 | 10.14.0.254/24 |
| hyps1401 | Proxmox VE 9 | – | 172.31.80.14/24 (gw/DNS 172.31.80.254) | bridge `vmnets` (sans IP) |
| VM 100 `debian14` | Debian 13.8 | – | – | 10.14.0.101 (DHCP) |

### Interfaces de fwns1401

| Interface pfSense | Nom | NIC | MAC | Réseau Proxmox |
|---|---|---|---|---|
| WAN | WAN | vtnet0 | BC:24:11:DA:90:05 | stuWan |
| LAN | **MGM** | vtnet1 | BC:24:11:C4:42:B0 | stuMgm |
| OPT1 | **VMNET** | vtnet2 | BC:24:11:E7:B3:75 | stuVmNet (non tagué, sans IP) |
| OPT2 | OPT2 | vtnet2.140 | – | VLAN 140 sur stuVmNet |

![Interfaces pfSense](images/labo1/pfsense-interfaces.png)
*Figure 1 – Console de fwns1401 : WAN, MGM, VMNET et le VLAN 140 (OPT2).*

### Interfaces de hyps1401

| NIC | MAC | Bridge | Réseau |
|---|---|---|---|
| nic0 | BC:24:11:9F:B2:7B | vmbr0 (172.31.80.14/24) | stuMgm |
| nic1 | BC:24:11:6E:FA:69 | `vmnets` (VLAN-aware) | stuVmNet |
| nic2 | BC:24:11:91:8A:66 | – (labo 2) | stuMig |
| nic3 | BC:24:11:05:92:AA | – (labo 2) | stuSan |

Disques : `vda` 8 Go (système, ext4), `vdb` + `vdc` 16 Go → pool ZFS `zfsvm` en miroir (RAID1).

### Services sur pfSense

- **DHCP** sur OPT2 : plage 10.14.0.100 – 10.14.0.200, passerelle et DNS 10.14.0.254.
- **Règle de pare-feu** OPT2 : pass, IPv4, any → any.
- **DNS Resolver** (unbound) : résolution récursive pour le réseau des VM.
- **NAT sortant** automatique vers le WAN.

## 2. Procédures

### 2.1 pfSense (fwns1401)

pfSense 2.9.0 était déjà installé sur le disque de la VM 4143 (l'installateur Netgate tournait encore en boucle depuis l'ISO : un *Reset* de la VM a suffi pour démarrer sur le disque). Toute la configuration a été faite depuis la console :

1. **Option 1 – Assign Interfaces** : création du VLAN 140 sur `vtnet2`, puis WAN = `vtnet0`, LAN = `vtnet1`, OPT1 = `vtnet2`, OPT2 = `vtnet2.140`.
2. **Option 2 – Set interface IP** :
   - WAN : statique 172.31.90.14/24, passerelle 172.31.90.254, pas d'IPv6, pas de DHCP.
   - LAN : statique 172.31.80.214/24, sans passerelle, pas de DHCP.
   - OPT2 : statique 10.14.0.254/24, sans passerelle, **serveur DHCP activé** (10.14.0.100 → 10.14.0.200).
3. **Option 7 – Ping** 8.8.8.8 : 3/3, l'accès Internet du WAN fonctionne.
4. **Option 8 – Shell** :
   - règle « tout autoriser » sur OPT2 : `easyrule pass opt2 any any any` ;
   - renommage LAN → **MGM** et OPT1 → **VMNET** (`config_set_path("interfaces/lan/descr", "MGM")`, puis `write_config()`).
5. **Option 5 – Reboot** pour que le DNS Resolver prenne en compte le nouveau sous-réseau.

### 2.2 Installation de Proxmox VE (hyps1401)

Depuis l'ISO `proxmox.iso` déjà attaché à la VM 4141, installateur graphique :

| Écran | Valeur |
|---|---|
| Target Harddisk | `/dev/vda` (8 Go), ext4 |
| Country / Time zone | Belgium / Europe/Brussels |
| Keyboard | U.S. English (la console noVNC envoie la position physique des touches) |
| Email | root@hyps1401.lab.ephec-ti.be |
| Management interface | `nic0` – BC:24:11:9F:B2:7B (**stuMgm**) |
| Hostname (FQDN) | `hyps1401.lab.ephec-ti.be` |
| IP / Gateway / DNS | 172.31.80.14/24 / 172.31.80.254 / 172.31.80.254 |

L'installateur signale qu'il ne crée pas de volume LVM-thin pour les VM (disque trop petit) : normal, les VM iront sur le pool ZFS.

### 2.3 Bridge `vmnets`

Bridge VLAN-aware sur la carte reliée à stuVmNet (`nic1`), sans adresse IP :

```bash
pvesh create /nodes/hyps1401/network --iface vmnets --type bridge \
  --bridge_ports nic1 --bridge_vlan_aware 1 --autostart 1
pvesh set /nodes/hyps1401/network      # applique la config (ifreload)
```

### 2.4 Validation du VLAN 140

Interface temporaire sur le VLAN 140 pour vérifier que le pfSense répond :

```bash
ip link add link vmnets name vmnets.140 type vlan id 140
ip addr add 10.14.0.253/24 dev vmnets.140
ip link set vmnets.140 up
bridge vlan add vid 140 dev vmnets self   # voir problème 3.2
ping -c 3 10.14.0.254
```

![Ping VLAN 140](images/labo1/validation-vlan140-ping.png)
*Figure 2 – hyps1401 joint le pfSense (10.14.0.254) sur le VLAN 140.*

Puis suppression, comme demandé :

```bash
ip link del vmnets.140
bridge vlan del vid 140 dev vmnets self
```

### 2.5 Stockage ZFS RAID1

```bash
pvesh create /nodes/hyps1401/disks/zfs --name zfsvm --raidlevel mirror \
  --devices /dev/vdb,/dev/vdc --add_storage 1
```

![ZFS](images/labo1/zfs-mirror.png)
*Figure 3 – Pool `zfsvm` (miroir vdb + vdc) ajouté comme stockage.*

### 2.6 ISO Debian

Téléchargée directement sur le stockage `local`, avec contrôle de la somme SHA-256 :

```bash
pvesh create /nodes/hyps1401/storage/local/download-url --content iso \
  --filename debian-13.8.0-amd64-netinst.iso \
  --url https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.8.0-amd64-netinst.iso \
  --checksum-algorithm sha256 --checksum 3770c7a5…931e
```

### 2.7 VM Debian

```bash
qm create 100 --name debian14 --memory 2048 --cores 2 --ostype l26 \
  --net0 virtio,bridge=vmnets,tag=140,firewall=0 \
  --virtio0 zfsvm:8 \
  --ide2 local:iso/debian-13.8.0-amd64-netinst.iso,media=cdrom \
  --serial0 socket --agent 1 --boot order=virtio0
```

- Disque **VirtIO Block** de 8 Go sur `zfsvm`.
- Carte réseau sur `vmnets`, **VLAN tag 140**, **pare-feu désactivé**.

La console graphique de hyps1401 (https://172.31.80.14:8006) n'est joignable que depuis le réseau de l'école. Debian a donc été installé en mode automatique (*preseed*), sur la console série (`qm terminal 100`). On a pris le noyau et l'initrd de l'ISO, et ajouté un fichier `preseed.cfg` dans l'initrd : clavier `be`, réseau en DHCP, partition unique, paquets *standard* + *ssh-server* + `qemu-guest-agent`. Une fois l'installation terminée, on retire les arguments de démarrage (`qm set 100 --delete args`) et la VM démarre sur son disque.

![Config hyps1401](images/labo1/hyps1401-reseau-vm.png)
*Figure 4 – `/etc/network/interfaces` de hyps1401, configuration de la VM 100 et stockages.*

### 2.8 Test de la VM

Via l'agent invité :

```bash
qm guest exec 100 -- sh -c "ip -4 -br addr; ip route; ping -c 3 8.8.8.8; ping -c 2 deb.debian.org"
```

![Internet depuis la VM](images/labo1/debian-internet.png)
*Figure 5 – `debian14` reçoit 10.14.0.101 du DHCP pfSense, sa route par défaut passe par 10.14.0.254, et elle joint Internet (IP et DNS).*

## 3. Problèmes rencontrés

### 3.1 Installateur pfSense bloqué

La VM fwns1401 tournait depuis 41 jours dans la boucle « Netgate Installer » (test de connectivité). pfSense était en fait déjà installé sur le disque : un *Reset* de la VM l'a fait démarrer dessus.

### 3.2 VLAN 140 injoignable depuis le bridge

Premier ping de `vmnets.140` vers 10.14.0.254 : *Destination Host Unreachable*. `bridge vlan show` montrait que `nic1` acceptait les VLAN 2–4094 (`bridge-vids`), mais que le bridge lui-même (`vmnets`, l'entrée *self*) n'avait que le VLAN 1. Une sous-interface VLAN posée sur un bridge VLAN-aware a besoin de ce VLAN sur *self* : `bridge vlan add vid 140 dev vmnets self` a réglé le problème. Les VM ne sont pas concernées, car Proxmox ajoute le tag sur leur port tap.

### 3.3 Console web : majuscules et symboles perdus

La console noVNC du Proxmox de l'école ne transmettait pas toujours la touche Maj (`$`, `"`, `>`, `_`, `|`, majuscules…). Les commandes du shell pfSense contenant ces caractères ont été écrites avec des codes octaux interprétés par `printf`, ou tapées par un petit script qui envoie de vraies frappes clavier selon la disposition US de la VM.

### 3.4 Mot de passe root de Debian sur la console série

Taper le mot de passe dans l'installateur Debian via la console série perdait des caractères (« passwords do not match »). Le preseed utilise donc directement le hash du mot de passe (`d-i passwd/root-password-crypted`) : plus aucune saisie pendant l'installation.
