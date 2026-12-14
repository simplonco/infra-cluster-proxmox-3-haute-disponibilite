---
title: "Cluster Proxmox 3 - Haute Disponibilité"
description: "Connecter un cluster Proxmox VE à un stockage partagé iSCSI et mettre en place la haute disponibilité d'une machine virtuelle"
show_toc: true
---

## Introduction

Dans cette ressource, nous allons explorer la mise en place de la haute disponibilité (HA) d'une machine virtuelle sous Proxmox VE en utilisant un stockage partagé iSCSI.

La haute disponibilité est une fonctionnalité essentielle pour garantir la continuité de service en cas de défaillance d'un nœud au sein d'un cluster. En configurant correctement le stockage partagé iSCSI, tous les nœuds du cluster pourront accéder simultanément aux mêmes données, permettant ainsi à une machine virtuelle de continuer à fonctionner même si un des nœuds devient indisponible.

Cette configuration assure non seulement une meilleure gestion des ressources, mais aussi une sécurité renforcée pour les applications critiques.

![](images/haute-disponibilite-illustration.png)

## 🎯 Objectifs

- ✅ Configurer un stockage partagé iSCSI et le connecter à un cluster Proxmox VE.
- ✅ Mettre en place la haute disponibilité (HA) pour une machine virtuelle dans un cluster Proxmox VE.
- ✅ Assurer la continuité de service en cas de défaillance d'un nœud au sein du cluster en configurant correctement la bascule automatique des machines virtuelles.
- ✅ Comprendre et implémenter les concepts fondamentaux de la haute disponibilité dans un environnement virtualisé.
- ✅ Interpréter les logs relatifs à la haute disponibilité pour assurer une gestion proactive du cluster.

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Cluster Proxmox 2 - Conception Réseau"](https://simplonco.github.io/infra-cluster-proxmox-2-conception-reseau/)

Assure-toi aussi que tu maîtrises les concepts de SAN iSCSI et de mise en cluster Proxmox VE, abordés dans les ressources [SAN iSCSI avec Linux](https://simplonco.github.io/infra-san-iscsi-avec-linux/) et [Cluster Proxmox 1 - Déploiement](https://simplonco.github.io/infra-cluster-proxmox-1-deploiement/).

Assure-toi enfin de disposer d'un cluster Proxmox à 3 nœuds opérationnel.

## 📢Contextualisation

### Stockage par défaut

Lors de l'installation d'un nœud Proxmox par défaut, on se retrouve avec 2 espaces de stockage locaux : `local` et `local-lvm` ou `local-zfs` (selon si on a choisi une installation basée sur `LVM` ou sur `ZFS`) :

![](images/stockages-locaux-par-defaut.png)

Ces stockages locaux sont déclarés dans le fichier `/etc/pve/storage.cfg` de chaque nœud Proxmox VE :

```bash
root@pve1:~# cat /etc/pve/storage.cfg
dir: local
        path /var/lib/vz
        content vztmpl,iso,backup

lvmthin: local-lvm
        thinpool data
        vgname pve
        content images,rootdir
```

### Problématiques

Dans la ressource [Cluster Proxmox 1 - Déploiement](https://simplonco.github.io/infra-cluster-proxmox-1-deploiement/), tu as découvert comment mettre en place un cluster de 3 nœuds Proxmox et expérimenté la migration d'une machine virtuelle d'un nœud à un autre.

Le cluster est fonctionnel, c'est un fait, mais il y a des détails importants qui méritent d'être explorés un peu plus en profondeur.

Proxmox VE permet de réaliser cette migration à chaud, c'est-à-dire sans arrêter la machine virtuelle, mais dans ce contexte, la migration peut avoir un impact significatif.

Lorsque tu as migré une machine virtuelle du nœud 1 vers le nœud 2, tu n'as pas seulement déplacé le contenu de la RAM et les opérations du processeur à travers le réseau. En réalité, tu as également transféré les fichiers de disque de la machine virtuelle, du stockage local-lvm (ou local-zfs) du nœud 1 vers le stockage local-lvm (ou local-zfs) du nœud 2.

Bien que cette opération soit transparente pour l'utilisateur, beaucoup de choses se passent en coulisses, ce qui met en lumière plusieurs problématiques :

💥**Problématique 1 :** Imagine une grosse machine virtuelle, avec des dizaines ou même des centaines de gigaoctets de données, comme une base de données lourde. La migration de cette VM prendra un certain temps.  
_Résultat : plus la taille du disque est grande, plus le temps de migration s'allonge._

💥**Problématique 2 :** Maintenant, imagine qu'un des nœuds, disons le nœud 1, héberge une machine virtuelle et qu'il tombe en panne à cause d'un problème matériel. Même si les autres nœuds du cluster fonctionnent parfaitement, ils ne peuvent plus accéder aux fichiers de la machine virtuelle stockée localement sur le nœud 1. De ce fait, impossible de redémarrer la VM sur un autre nœud.  
_Résultat : la continuité de service de la VM est interrompue._

### Haute disponibilité

Notre objectif est justement de garantir que même si un nœud est défaillant, indisponible ou nécessite une opération de maintenance, la machine virtuelle hébergée continue de fonctionner sur un autre nœud du cluster, **automatiquement et sans intervention humaine**.

C’est ce qu’on appelle la **haute disponibilité**, et c'est crucial pour assurer un service ininterrompu dans un environnement de production pour des applications dites "critiques".

La haute disponibilité ne se résume pas à une simple option à activer, c'est avant tout une question de **conception architecturale**, où chaque élément est pensé pour garantir que le service reste accessible en toutes circonstances.

Ça tombe bien, tous les éléments que nous avons déployés et les configurations que nous avons réalisées, comme le cluster et la conception réseau, avaient justement pour objectif de préparer l'environnement à supporter la haute disponibilité !

### Stockage partagé

C'est là qu'intervient le concept de stockage partagé, essentiel dans un cluster d'hyperviseurs (Proxmox ou autre) pour gérer efficacement les ressources et garantir une haute disponibilité.

Le stockage partagé **permet à tous les nœuds du cluster d'accéder simultanément aux mêmes données**, dans notre cas de cluster d'hyperviseurs, aux disques des VM ou conteneurs.

Lorsque l'on parle de stockage partagé, il ne s'agit pas forcément de stockage distant ou réseau comme peuvent l'être les solutions de **NAS** ou de **SAN**.

En effet, il existe des solutions comme [GlusterFS](https://fr.wikipedia.org/wiki/GlusterFS) et [Ceph/RBD](https://fr.wikipedia.org/wiki/Ceph) qui permettent de mettre en commun le stockage local de plusieurs nœuds pour en faire un stockage partagé, créant ainsi une sorte de "pool" de [**stockage distribué**](https://forum.huawei.com/enterprise/fr/Explication-de-l-Architecture-de-Stockage-Distribu%C3%A9-De-quoi-s-agit-il-et-Quels-sont-ses-Avantages-et-ses-inconv%C3%A9nients/thread/667502947849879552-667481003008077824).

Dans ce contexte, la mise en place d'un stockage partagé entre les nœuds du cluster est primordiale et fait partie des composantes essentielles à la mise en place de services hautement disponibles.

Nous verrons que Proxmox VE dispose d'une autre fonctionnalité, qui permet de se passer d'un stockage partagé : **la réplication**.

## 🔋Stockage Proxmox

Pour aborder cette question du stockage, tu peux parcourir la documentation de Proxmox VE :

[https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_storage](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_storage)

### Types de stockage

Il existe essentiellement deux classes différentes de types de stockage dans Proxmox VE :

- **Stockage au niveau des fichiers :** Les technologies de stockage au niveau des fichiers permettent d'accéder à un système de fichiers complet. Elles sont en général plus flexibles que tout stockage au niveau des blocs (voir ci-dessous) et te permettent de stocker du contenu de tout type.

- **Stockage au niveau des blocs :** Permet de stocker des _images brutes_ de grande taille. Il n'est généralement pas possible de stocker d'autres fichiers (ISO, sauvegardes, ..) sur de tels types de stockage. La plupart des implémentations de stockage au niveau des blocs modernes prennent en charge les snapshots et les clones.

Dans le contexte de stockage en mode bloc, une **image brute** (souvent appelée "**raw image**") est un fichier qui contient une représentation bit par bit d'un disque dur ou d'une partition.

Contrairement à des formats plus sophistiqués comme **qcow2** ou **vmdk**, qui peuvent inclure des fonctionnalités avancées comme la compression, les snapshots ou le chiffrement, une image brute est un fichier simple, sans aucune métadonnée ou compression ajoutée.

Lorsque l'on parle de type de contenu, on peut citer :

- **images** : Images de machines virtuelles QEMU/KVM. Ces images sont les disques des VM et des conteneurs
- **répertoire racine (rootdir)** : Permet de stocker les données du conteneur
- **vztmpl** : Modèles de conteneurs
- **sauvegarde (backup)** : Fichiers de sauvegarde (*vzdump*). L'outil de sauvegarde intégré crée des instantanés cohérents des conteneurs en cours d'exécution et des VM. Il crée une archive des données VM ou CT qui inclut les fichiers de configuration
- **iso** : Images ISO
- **extraits (snippets)** : Fichiers d'extraits, par exemple des scripts de hook invité. Il s'agit de fichiers de configuration personnalisés

Par exemple, le stockage par défaut `local` prend en charge les fichiers `VZdump`, les images `iso` et les modèles de conteneur `VZtmpl`.

Le stockage `local-LVM` ou `local-ZFS` (selon comment tu as déployé ton nœud) quant à lui, permet de stocker des `images disque` et des `conteneurs`.

![](images/types-de-contenu-stockages-locaux.png)

- **Stockage Local** : Son emplacement par défaut est généralement `/var/lib/vz/<vmID>`
- **Stockage Local-LVM** : Pour les configurations utilisant LVM, l'emplacement est un volume logique dans un groupe de volumes LVM `/dev/pve/`.

Exemple avec l'emplacement du disque virtuel de la VM 100 :

```bash
root@pve2:~# lvdisplay
...
 --- Logical volume ---
  LV Path                /dev/pve/vm-100-disk-0
  LV Name                vm-100-disk-0
  VG Name                pve
  LV UUID                360ofm-gg0O-pvhm-7SWv-giDU-7c4w-l6XwY9
  LV Write Access        read/write
  LV Creation host, time pve2, 2024-08-17 08:40:59 +0200
  LV Pool name           data
  LV Status              available
  # open                 0
  LV Size                5.00 GiB
  Mapped size            100.00%
  Current LE             1280
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           252:6
```

### Stockages pris en charge par Proxmox VE

Proxmox VE utilise un système de plugins pour la connexion au stockage (qu'il soit local ou distant).

Proxmox VE prend en charge les stockages suivants, chacun apportant son lot de fonctionnalités et/ou de contraintes :

| **Description** | **Type de plugin** | **Type**        | **Stockage Partagé**                  | **Snapshot**                   | **Clone**         | **Type de contenu**                                     |
| --------------- | ------------------ | --------------- | ------------------------------------- | ------------------------------ | ----------------- | ------------------------------------------------------- |
| ZFS (local)     | zfspool            | Fichier et bloc | Non                                   | Oui                            | Oui               | VM images, rootdir                                      |
| Directory       | dir                | Fichier         | Non                                   | Non (mais possible avec qcow2) | (qcow2)           | VM images, iso, vztmpl, Backup files, Snippets          |
| BTRFS           | btrfs              | Fichier         | Non                                   | Oui                            | Non               | VM images                                               |
| NFS             | nfs                | Fichier         | Oui                                   | Non (mais possible avec qcow2) | (qcow2)           | VM images, iso, vztmpl, Backup files, Snippets, rootdir |
| CIFS            | cifs               | Fichier         | Oui                                   | Non (mais possible avec qcow2) | (qcow2)           | VM images, iso, vztmpl, Backup files, Snippets, rootdir |
| Proxmox Backup  | pbs                | Fichier et bloc | Oui                                   | n/a                            | n/a               | Backup files                                            |
| GlusterFS       | glusterfs          | Fichier         | Oui                                   | Non (mais possible avec qcow2) | (qcow2)           | VM images, iso, vztmpl, Backup files, Snippets          |
| CephFS          | cephfs             | Fichier         | Oui                                   | Oui                            | Non (pas garanti) | iso, vztmpl, Backup files, Snippets                     |
| LVM             | lvm                | Bloc            | Non (possible si LVM sur iSCSI ou FC) | Non                            | Non               | VM images, rootdir                                      |
| LVM-thin        | lvmthin            | Bloc            | Non                                   | Oui                            | Oui               | VM images, rootdir                                      |
| iSCSI/kernel    | iscsi              | Bloc            | Oui                                   | Non                            | Non               | VM images                                               |
| iSCSI/libiscsi  | iscsidirect        | Bloc            | Oui                                   | Non                            | Non               | VM images                                               |
| Ceph/RBD        | rbd                | Bloc            | Oui                                   | Oui                            | Oui               | VM images, rootdir                                      |
| ZFS over iSCSI  | zfs                | Bloc            | Oui                                   | Oui                            | Non               | VM images                                               |

Tous les types de stockage ne supportent pas tous les types de contenu et de fonctionnalités.  
Il est donc essentiel de bien choisir le type de stockage à déployer pour éviter de se retrouver avec une solution inadaptée à l'usage prévu (comme le stockage d'images ISO, de machines virtuelles, ou de conteneurs), ou incompatible avec les fonctionnalités envisagées (comme les snapshots ou les clones).
{:.alert-warning}

## 📨 Fonctionnalité de réplication

La réplication dans un cluster Proxmox VE est une fonctionnalité qui permet de copier les machines virtuelles et les conteneurs d'un nœud à un autre au sein du cluster.

Ce mode de réplication permet de synchroniser deux stockages locaux via le réseau de manière asynchrone (pas en temps réel mais selon un intervalle défini), et permet de s'affranchir de solutions de stockage externe comme un NAS ou un SAN.

La réplication est principalement utilisée pour garantir que les données de tes machines virtuelles sont dupliquées sur un autre nœud du cluster. En cas de défaillance d'un nœud, tu pourras rapidement redémarrer la VM sur un autre nœud sans perte de données.

Cette solution est judicieuse pour les petites structures ne disposant pas de gros moyens.

***Comment ça fonctionne ?***

1. Tu définis un nœud source (où la VM s'exécute) et un nœud destination (où la VM sera répliquée).
2. La réplication peut être configurée pour se faire à des intervalles réguliers (minimum 1 minute, maximum 1 semaine).
3. Lors de la réplication, Proxmox VE prend un snapshot de la VM et envoie uniquement les différences (deltas) depuis la dernière réplication au nœud de destination.

Processus : Lors de la première réplication, une copie complète de la VM est envoyée au nœud destination. Pour les réplications suivantes, seules les modifications (deltas) depuis la dernière réplication sont envoyées. Les données répliquées sont stockées sur le disque local du nœud de destination, prêtes à être utilisées si nécessaire. Si le nœud source tombe en panne, tu peux démarrer la VM répliquée sur le nœud destination. Les données seront à jour jusqu'au moment de la dernière réplication.

Cette fonctionnalité n'est disponible que pour les stockages locaux de type `ZFS`.  
Si tu as installé tes nœuds avec du stockage `LVM`, tu ne pourras pas mettre en place la fonctionnalité de réplication.
{:.alert-warning}

On peut combiner cette fonctionnalité et la fonctionnalité de Haute Disponibilité (que nous verrons plus tard) afin de démarrer automatiquement la VM sur le nœud répliqué en cas de défaillance du premier nœud.

### Mise en pratique

Place-toi au niveau de la VM, clique sur `Réplication` puis `Ajouter`. Ensuite, configure ton **job de réplication** en indiquant l'intervalle de synchronisation (ici 5 minutes) :

![](images/job-de-replication.png)

Comme le stockage est un stockage `LVM`, on ne peut pas aller jusqu'au bout et on obtient une erreur lors de la création du job :

![](images/erreur-replication-lvm.png)

## 📂 Stockage distant iSCSI

Pour implémenter une connexion iSCSI dans un cluster Proxmox, plusieurs approches peuvent être envisagées, chacune avec ses propres avantages et configurations.

On peut citer :

- **iSCSI** : La connexion directe entre le cluster Proxmox et une cible iSCSI brute (disque, partition ou volume). Conséquence : le cluster Proxmox a accès à un périphérique (le LUN distant) en mode bloc. Si l'on crée une VM en utilisant ce stockage, Proxmox va encapsuler les commandes SCSI dans le protocole iSCSI pour les transmettre au SAN. De ce fait, on va disposer d'un stockage partagé entre plusieurs initiateurs (les nœuds), mais Proxmox ne pourra pas proposer de fonctionnalités telles que le snapshot ou le clonage car ce n'est pas lui qui pilote le système de fichiers distant, mais le SAN.

- **ZFS over iSCSI** : La connexion du cluster Proxmox à une cible iSCSI formatée via un système de fichiers comme ZFS. Conséquence : Proxmox accède à une machine distante disposant d'un pool ZFS comme stockage et d'une implémentation cible iSCSI via ssh. Pour chaque disque invité, Proxmox VE crée un ZVOL (volume ZFS) et l'exporte en tant que LUN iSCSI. Ce LUN est utilisé par Proxmox VE pour le disque invité. On gagne en fonctionnalité par rapport à la connexion iSCSI simple, on pourra utiliser des snapshots sur nos VM mais toujours pas de clonage.

| Type de Storage | Types de contenu | Formats d'image | Partagé | Instantanés | Clones |
| --------------- | ---------------- | --------------- | ------- | ----------- | ------ |
| iSCSI           | images           | raw             | yes     | no          | no     |
| ZFS over iSCSI  | images           | raw             | yes     | yes         | no     |

> Dans notre mise en pratique, nous allons implémenter une configuration **iSCSI simple**.

## 🔧 Mise en pratique

### Prérequis

Si tu as bien réalisé les ressources indiquées en pré-requis, ton infrastructure virtuelle doit ressembler à l'une ou l'autre de ces images (selon si tu as mis en place des réseaux dédiés pour le cluster et la migration, ou non) :

![](images/architecture-cluster-sans-reseau-migration.png)

![](images/architecture-cluster-avec-reseau-migration.png)

Une fois la mise en place de notre stockage distant, notre architecture ressemblera à ceci :

![](images/architecture-avec-stockage-iscsi.png)

---

### Préparation du LUN iSCSI

#### Serveur SAN

##### Besoins

Pour la suite de la ressource, tu auras besoin d'un serveur virtuel Debian opérationnel dans ton environnement de laboratoire. Ce serveur fera office de SAN iSCSI.

Ce serveur Debian disposera de :

- 2 disques :
  - `sda` : contenant le système d'exploitation
  - `sdb` : qui sera la cible iSCSI - 30 Go
- 2 cartes réseaux :
  - 1 carte dans le réseau d'administration/de management du cluster Proxmox
  - 1 carte dans le réseau de stockage du cluster iSCSI

Donne une adresse IP statique à chaque carte réseau de ce serveur, et assure-toi que chaque nœud peut contacter cette machine sur son réseau de stockage.

Pour cette ressource, la configuration de ce serveur est la suivante :

- Disques :

```bash
root@san-iscsi:~# lsblk
NAME                 MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda                    8:0    0   20G  0 disk
├─sda1                 8:1    0  953M  0 part /boot
├─sda2                 8:2    0    1K  0 part
├─sda5                 8:5    0  1,9G  0 part [SWAP]
├─sda6                 8:6    0   14G  0 part /
├─sda7                 8:7    0  953M  0 part /home
└─sda8                 8:8    0  1,9G  0 part /var
sdb                    8:48   0   30G  0 disk
sr0                   11:0    1 1024M  0 rom
```

- Réseau :
  - Réseau de management : `ens33` : 10.10.10.48/24
  - Réseau de stockage : `ens36` : 10.10.11.48/24

##### Configuration du LUN iSCSI

Dans la ressource qui aborde le sujet de la mise en place d'un SAN iSCSI avec Linux, nous avons utilisé le paquet `tgt` pour mettre en place un LUN sur un serveur Debian.  
Nous procéderons de la même manière.

N'hésite pas à te référer à la ressource en question :

[SAN iSCSI avec Linux](https://simplonco.github.io/infra-san-iscsi-avec-linux/)
{:.alert-info}

Pour rappel, voici les configurations à réaliser sur ton SAN iSCSI :

1\. ✨ Installation du paquet `tgt` et configuration du service :

```bash
root@san-iscsi:~# apt install tgt -y
root@san-iscsi:~# systemctl enable tgt.service
root@san-iscsi:~# systemctl start tgt.service
```

2\. ✨ Création du fichier de configuration de `tgt` pour définir la ou les cibles iSCSI :

```bash
root@san-iscsi:~# nano /etc/tgt/conf.d/iscsi_targets.conf
```

3\. ✨ Déclaration d'une cible iSCSI dans ce fichier de configuration :

```text
<target iqn.2024-08.lab.wilder:target01>
        backing-store /dev/sdb
        initiator-address ALL
</target>
```

4\. ✨ Petite variante en ce qui concerne ce fichier de configuration comparé à la ressource [SAN iSCSI avec Linux](https://simplonco.github.io/infra-san-iscsi-avec-linux/). Toujours dans un objectif de respect des bonnes pratiques, nous allons cette fois-ci utiliser l'authentification [CHAP (Challenge-Handshake Authentication Protocol)](https://fr.wikipedia.org/wiki/Challenge-Handshake_Authentication_Protocol) afin de déclarer les initiateurs iSCSI autorisés à se connecter à ce LUN :

```text
<target iqn.2024-08.lab.wilder:target01>
        backing-store /dev/sdb
        initiator-address 10.10.11.45
        initiator-address 10.10.11.46
        initiator-address 10.10.11.47
        incominguser prox wilder
</target>
```

On retrouve :

- Le nom IQN de la cible iSCSI
- Les adresses IPv4 des initiateurs iSCSI autorisés à s'y connecter
- Le username (prox) et le password (wilder) à utiliser pour l'authentification CHAP

5\. ✨ Enfin, on redémarre le service `tgt` et on vérifie :

```bash
root@san-iscsi:~# systemctl restart tgt.service

root@san-iscsi:~# systemctl status tgt.service
```

La configuration sur ton serveur SAN iSCSI est terminée.

### Configuration des nœuds Proxmox (initiateurs)

Nous allons connecter notre cluster Proxmox au LUN iSCSI créé précédemment.

La procédure est à réaliser en ligne de commande **depuis chacun des nœuds Proxmox** participant au cluster.

Dans un premier temps, nous allons découvrir le LUN iSCSI à partir de chaque initiateur (chaque nœud du cluster Proxmox).

Tu peux accéder au terminal d'un nœud depuis le portail web d'un nœud ou via une connexion SSH depuis ta machine physique par exemple (en utilisant le réseau d'administration/management 😜).

Voici le récapitulatif des commandes à saisir sur tes nœuds Proxmox (le paquet `open-iscsi` est déjà installé par défaut) :

✨ 1. Déclaration d'un nom IQN pour ce nœud (facultatif mais c'est bien d'avoir la maîtrise sur les noms IQN) :

```bash
root@pve1:~# nano /etc/iscsi/initiatorname.iscsi
```

Dans le fichier de configuration `initiatorname.iscsi`, modifie la ligne de déclaration du nom IQN du nœud, exemple :

```text
InitiatorName=iqn.2024-08.lab.wilder:pve01
```

✨ 2. Configuration de l'initiateur iSCSI :

```bash
root@pve1:~# nano /etc/iscsi/iscsid.conf
```

Dans le fichier de configuration `iscsid.conf`, change les lignes comme ceci :

```text
node.startup = automatic

# Décommente et renseigne l'authentification CHAP de la cible, en adaptant
# les informations à ta propre configuration (les informations que tu as
# déclarées dans le fichier `/etc/tgt/conf.d/iscsi_targets.conf` de ton SAN) :
node.session.auth.authmethod = CHAP
node.session.auth.username = prox
node.session.auth.password = wilder
```

✨ 3. Redémarre le service `open-iscsi` :

```bash
root@pve1:~# systemctl restart open-iscsi.service
# ou
root@pve1:~# systemctl restart iscsid.service
```

✨ 4. Découverte de la cible iSCSI, en renseignant l'adresse IP de ton SAN (l'adresse IP qui fait partie du réseau de stockage bien sûr) :

```bash
root@pve1:~# iscsiadm -m discovery -t sendtargets -p 10.10.11.48
10.10.11.48:3260,1 iqn.2024-08.lab.wilder:target01
```

N'oublie pas de réaliser cette même procédure sur tous tes nœuds de cluster, en modifiant le nom IQN que tu souhaites pour ce nœud (le reste de la procédure est la même).
{:.alert-warning}

Sur chaque nœud, tu devrais obtenir une arborescence similaire à celle-ci :

```bash
root@pve1:~# tree /etc/iscsi/nodes/
/etc/iscsi/nodes/
├── iqn.2024-08.lab.wilder:target01
│   └── 10.10.11.48,3260,1
│       └── default
```

### Connexion au LUN

✨ Rends-toi sur l'interface GUI de ton cluster Proxmox (`https://<ip_noeud>:8006`).

Pour rappel, un cluster Proxmox fonctionne en mode actif/actif, c'est-à-dire que n'importe quel nœud participant au cluster peut servir de nœud d'administration.

✨ Dans la partie `Centre de données`, navigue jusqu'au menu `Stockage`, clique sur `Ajouter`, puis sur `iSCSI`, comme dans l'image ci-après :

![](images/ajouter-stockage-iscsi.png)

✨ Ici, renseigne l'`ID`, il s'agit d'un nom que tu choisis et qui est assez explicite, car c'est ce nom qui apparaîtra comme nom de stockage.  
Renseigne aussi l'adresse IP du serveur iSCSI dans le champ `Portal` (toujours dans son réseau de stockage).  
Le champ `Cible` devrait se renseigner automatiquement, il s'agit du LUN.  
Vérifie que les cases `Activer` et `Utiliser directement les LUN` soient cochées et ne renseigne pas le champ de restriction `Noeuds`.

![](images/configuration-stockage-iscsi.png)

✨ Après avoir validé, le stockage iSCSI en mode bloc est accessible depuis les 3 nœuds du cluster.

![](images/stockage-iscsi-sur-les-3-noeuds.png)

Tes 3 nœuds sont correctement connectés au LUN iSCSI distant.

### Création d'une VM

✨ Crée une machine virtuelle, puis indique lors de la phase de sélection de l'emplacement du disque dur, le stockage iSCSI créé précédemment dans le champ `Stockage`, et le LUN dans le champ `Image disque`.

![](images/creation-vm-disque-iscsi.png)

✨ Une fois la configuration effectuée, démarre la VM, tu devrais tomber sur l'invite d'installation de l'ISO. Va jusqu'au bout de l'installation afin de disposer d'une machine opérationnelle.

![](images/vm-installation-iso.png)

> Tu as certainement remarqué que tu n'as pas été obligé de formater le LUN iSCSI dans un système de fichiers (ZFS, BTRFS...) pour pouvoir y stocker les disques de ta machine virtuelle.  
> C'est normal, souviens-toi, un stockage iSCSI est un stockage en mode bloc, cela signifie que Proxmox utilise le LUN pour créer des volumes logiques ou des systèmes de fichiers à l'intérieur de la machine virtuelle elle-même.
>
> En fait, c'est comme disposer d'un disque local (sda, sdb, sdc ...), sauf qu'il est hébergé sur un serveur distant et accessible par tous les nœuds de ton cluster.

## 📚 Haute disponibilité

Maintenant que notre architecture de cluster Proxmox dispose de 3 nœuds, d'une configuration au niveau du réseau optimale, d'un espace de stockage partagé accessible par tous les nœuds, et que nous avons une machine virtuelle stockée sur cet espace partagé, toutes les conditions sont réunies pour mettre en place la Haute Disponibilité de la machine virtuelle.

### Création d’un groupe de haute disponibilité

✨ Afin de mettre en place la haute disponibilité, il faut se rendre dans l’onglet `Datacenter` puis dans la section `HA` et cliquer sur `Groups`.

✨ Pour créer un groupe, clique sur `Create`. Dans cette fenêtre, renseigne un nom de groupe HA et sélectionne les hyperviseurs à intégrer à ce groupe :

![](images/creation-groupe-ha.png)

### Ajout d’une machine virtuelle au groupe HA

Avant de mettre en place la haute disponibilité sur une machine virtuelle, il faut **supprimer le lecteur DVD contenant l'image ISO**.  
En effet, ce périphérique est un périphérique local au nœud (il est hébergé dans le stockage `Local` du nœud) et on aura une erreur lors de la migration de la machine virtuelle.
{:.alert-warning}

✨ Dans le dashboard, sélectionne la machine virtuelle que tu souhaites rendre hautement disponible puis rends-toi dans le menu déroulant `Plus` et clique sur `Gérer la Haute disponibilité` :

![](images/gerer-haute-disponibilite.png)

✨ Dans cette fenêtre, il suffit de sélectionner le groupe précédemment créé :

![](images/selection-groupe-ha.png)

✨ La machine virtuelle fait partie des ressources de haute disponibilité :

![](images/ressources-ha.png)

### Test de la haute disponibilité

Nous allons rendre indisponible le nœud qui héberge la machine virtuelle en l'éteignant afin de simuler une défaillance.

![](images/test-bascule-ha.png)

Lorsque le nœud est rendu indisponible, la machine virtuelle a été automatiquement migrée sur un autre nœud.

### Logs migration

Pour fournir la haute disponibilité, deux démons s'exécutent sur chaque nœud :

- **pve-ha-lrm** : Le gestionnaire de ressources locales (LRM), qui contrôle les services exécutés sur le nœud local. Il lit les états demandés pour ses services à partir du fichier d'état actuel du gestionnaire et exécute les commandes correspondantes.

- **pve-ha-crm** : Le gestionnaire de ressources du cluster (CRM), qui prend les décisions à l'échelle du cluster. Il envoie des commandes au LRM, traite les résultats et déplace les ressources vers d'autres nœuds en cas de problème. Le CRM gère également la séparation des nœuds.

Il peut être intéressant de voir ce qui s'est passé au niveau des logs du cluster lors de cette bascule HA.

La documentation indique :  
_"La pile HA enregistre chaque action qu'elle effectue. Cela permet de comprendre ce qui se passe dans le cluster et pourquoi. Il est important ici de voir ce que les deux démons, le LRM et le CRM, ont fait. Vous pouvez utiliser `journalctl -u pve-ha-lrm` sur le(s) nœud(s) où se trouve le service et la même commande pour le `pve-ha-crm` sur le nœud qui est le maître actuel."_

Dans l'image ci-dessous, on peut voir que le master node est le node `pve3` :

![](images/statut-ha-noeud-maitre.png)

✨ On ouvre un terminal sur ce nœud, afin d'observer ce qui s'est passé au niveau du daemon **HA-CRM** (Cluster Resource Manager) depuis 1 heure, à l'aide de `journalctl` :

```bash
root@pve3:~# journalctl --since "1 hour ago" -u pve-ha-crm.service

Aug 18 11:14:44 pve3 pve-ha-crm[1083]: successfully acquired lock 'ha_manager_lock'
Aug 18 11:14:44 pve3 pve-ha-crm[1083]: watchdog active
Aug 18 11:14:44 pve3 pve-ha-crm[1083]: status change slave => master
Aug 18 11:14:44 pve3 pve-ha-crm[1083]: node 'pve1': state changed from 'online' => 'unknown'
Aug 18 11:15:44 pve3 pve-ha-crm[1083]: service 'vm:101': state changed from 'started' to 'fence'
Aug 18 11:15:44 pve3 pve-ha-crm[1083]: node 'pve1': state changed from 'unknown' => 'fence'
Aug 18 11:15:54 pve3 pve-ha-crm[1083]: successfully acquired lock 'ha_agent_pve1_lock'
Aug 18 11:15:54 pve3 pve-ha-crm[1083]: fencing: acknowledged - got agent lock for node 'pve1'
Aug 18 11:15:54 pve3 pve-ha-crm[1083]: node 'pve1': state changed from 'fence' => 'unknown'
Aug 18 11:15:54 pve3 pve-ha-crm[1083]: service 'vm:101': state changed from 'fence' to 'recovery'
Aug 18 11:15:54 pve3 pve-ha-crm[1083]: recover service 'vm:101' from fenced node 'pve1' to node 'pve2'
Aug 18 11:15:54 pve3 pve-ha-crm[1083]: service 'vm:101': state changed from 'recovery' to 'started'  (node = pve2)
```

**Interprétation des lignes de logs :**

- **`Aug 18 11:14:44 pve3 pve-ha-crm[1083]: successfully acquired lock 'ha_manager_lock'`** : Le nœud `pve3` a réussi à acquérir le verrou HA (ha_manager_lock), lui permettant de prendre le contrôle du service de gestion de la haute disponibilité.
- **`Aug 18 11:14:44 pve3 pve-ha-crm[1083]: watchdog active`** : Le watchdog (un mécanisme de surveillance) est activé, garantissant que le service HA est surveillé et que des actions correctives seront prises en cas de problème.
- **`Aug 18 11:14:44 pve3 pve-ha-crm[1083]: status change slave => master`** : Le nœud `pve3` change de statut, passant de `slave` (esclave) à `master` (maître), signifiant qu'il prend le rôle principal dans la gestion HA.
- **`Aug 18 11:14:44 pve3 pve-ha-crm[1083]: node 'pve1': state changed from 'online' => 'unknown'`** : Le nœud `pve1` est passé de l'état `online` (en ligne) à `unknown` (inconnu). Cela indique que le nœud n'est plus accessible ou ne répond plus, ce qui déclenche une action de gestion HA.
- **`Aug 18 11:15:44 pve3 pve-ha-crm[1083]: service 'vm:101': state changed from 'started' to 'fence'`** : Le service associé à la machine virtuelle `vm:101` passe de l'état `started` (démarré) à `fence`. Le _fencing_ est un mécanisme de protection où le nœud problématique est isolé pour protéger les ressources du cluster.
- **`Aug 18 11:15:44 pve3 pve-ha-crm[1083]: node 'pve1': state changed from 'unknown' => 'fence'`** : Le nœud `pve1` est maintenant marqué comme `fence`, ce qui signifie qu'il a été isolé ou coupé par le cluster pour éviter des problèmes de corruption des données ou de conflit.
- **`Aug 18 11:15:54 pve3 pve-ha-crm[1083]: successfully acquired lock 'ha_agent_pve1_lock'`** : Le nœud `pve3` a réussi à acquérir le verrou `ha_agent_pve1_lock`, ce qui lui permet de procéder aux actions de _fencing_ pour le nœud `pve1`.
- **`Aug 18 11:15:54 pve3 pve-ha-crm[1083]: fencing: acknowledged - got agent lock for node 'pve1'`** : Le _fencing_ pour le nœud `pve1` est reconnu et confirmé, indiquant que les actions de protection ont été exécutées avec succès.
- **`Aug 18 11:15:54 pve3 pve-ha-crm[1083]: node 'pve1': state changed from 'fence' => 'unknown'`** : Après le _fencing_, le nœud `pve1` revient à l'état `unknown`, car il est toujours inaccessible ou hors ligne.
- **`Aug 18 11:15:54 pve3 pve-ha-crm[1083]: service 'vm:101': state changed from 'fence' to 'recovery'`** : Le service pour `vm:101` passe de l'état `fence` à `recovery`, indiquant que le cluster commence à récupérer la machine virtuelle sur un autre nœud.
- **`Aug 18 11:15:54 pve3 pve-ha-crm[1083]: recover service 'vm:101' from fenced node 'pve1' to node 'pve2'`** : La récupération de la machine virtuelle `vm:101` est effectuée en la déplaçant du nœud isolé `pve1` vers le nœud `pve2`.
- **`Aug 18 11:15:54 pve3 pve-ha-crm[1083]: service 'vm:101': state changed from 'recovery' to 'started' (node = pve2)`** : Le service pour `vm:101` est maintenant démarré sur le nœud `pve2`, indiquant que la machine virtuelle a été migrée avec succès et est de nouveau opérationnelle sur un autre nœud du cluster.

Ces logs montrent le processus de bascule de la haute disponibilité (HA) dans un cluster Proxmox VE lorsqu'un nœud devient indisponible.

Le cluster détecte l'indisponibilité du nœud `pve1`, effectue un [fencing](https://pve.proxmox.com/wiki/Fencing) pour protéger les ressources, et migre la machine virtuelle affectée (`vm:101`) vers un autre nœud (`pve2`), tout en assurant que le service est restauré et fonctionnel.

**Tu peux en apprendre plus sur le fonctionnement de la HA en parcourant la documentation :**

[https://pve.proxmox.com/pve-docs/chapter-ha-manager.html](https://pve.proxmox.com/pve-docs/chapter-ha-manager.html)
{:.alert-info}

---

## ☝️Conclusion

Au cours de cette ressource, tu as appris à configurer la haute disponibilité d'une machine virtuelle dans un cluster Proxmox VE en utilisant un stockage partagé de type bloc iSCSI.

Grâce à cette configuration, tu es désormais capable de garantir la continuité des services, même en cas de défaillance d'un nœud du cluster.

Tu as également acquis des compétences essentielles en matière de gestion du stockage partagé et de configuration de la haute disponibilité.

Cette ressource t'a permis de comprendre l'importance de la haute disponibilité dans un environnement de production, où la fiabilité et la résilience de l'infrastructure sont primordiales.

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Qu'est-ce que la haute disponibilité (HA) dans le contexte d'un cluster Proxmox VE ?", "options": ["Un système de surveillance des performances du cluster", "Une fonctionnalité permettant de migrer automatiquement une VM en cas de panne d'un nœud", "Une méthode de sauvegarde des données critiques", "Un protocole de communication entre les nœuds du cluster"], "correct": 1}, {"question": "Quel type de stockage Proxmox VE utilise-t-il par défaut pour stocker les disques des machines virtuelles et des conteneurs ?", "options": ["NFS", "iSCSI", "LVM ou ZFS", "CIFS"], "correct": 2}, {"question": "Quelle est la limitation principale d'un stockage iSCSI en mode bloc simple dans Proxmox VE ?", "options": ["Il ne supporte pas la haute disponibilité", "Il ne permet pas l'utilisation des snapshots ou des clones", "Il est incompatible avec les machines virtuelles", "Il ne peut pas être partagé entre plusieurs nœuds"], "correct": 1}, {"question": "Dans un cluster Proxmox VE, que se passe-t-il si le nœud hébergeant une VM en HA tombe en panne ?", "options": ["La VM est définitivement arrêtée", "La VM est migrée automatiquement vers un autre nœud disponible", "La VM continue de fonctionner sur le nœud en panne", "La VM est répliquée sur tous les nœuds du cluster"], "correct": 1}, {"question": "Quel fichier de configuration Proxmox contient les paramètres des stockages locaux par défaut ?", "options": ["/etc/pve/ha.cfg", "/etc/pve/storage.cfg", "/etc/proxmox/storage.conf", "/etc/pve/cluster.conf"], "correct": 1}, {"question": "Quelle fonctionnalité Proxmox permet de synchroniser deux stockages locaux via le réseau, sans avoir besoin d'un stockage externe ?", "options": ["Haute Disponibilité", "Réplication", "Clonage", "Sauvegarde incrémentielle"], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

### 🎯 Objectif du Challenge

Dans ce challenge, tu vas mettre en application les compétences abordées dans la ressource en configurant un environnement complet de haute disponibilité sous Proxmox VE.

Tu déploieras un serveur Debian virtuel configuré en tant que SAN iSCSI avec un LUN, puis tu connecteras ton cluster Proxmox à ce LUN.

Ensuite, tu déploieras une machine virtuelle avec son disque stocké sur le LUN iSCSI, mettras en place la haute disponibilité (HA) pour cette VM, et simuleras une panne du nœud l'hébergeant pour vérifier que la HA fonctionne correctement.

### 🔧 Étapes à Suivre

#### 1. Déploiement du Serveur SAN iSCSI

- Déploie un serveur Debian virtuel dans ton environnement Proxmox.
- Installe et configure le paquet `tgt` pour créer un SAN iSCSI.
- Crée un LUN sur ce serveur en utilisant un disque dédié.
- Configure l'authentification CHAP pour sécuriser l'accès à la cible iSCSI.

#### 2. Connexion du Cluster Proxmox au LUN iSCSI

- Depuis chaque nœud du cluster Proxmox, configure les initiateurs iSCSI pour découvrir le LUN créé sur le serveur Debian.
- Assure-toi que le LUN est bien visible et accessible depuis tous les nœuds du cluster.

#### 3. Déploiement d'une Machine Virtuelle

- Crée une nouvelle machine virtuelle dans Proxmox, en sélectionnant le LUN iSCSI comme stockage pour le disque dur de la VM.
- Installe un système d'exploitation (par exemple, Debian sans bureau) sur cette VM pour la rendre opérationnelle.

#### 4. Mise en Place de la Haute Disponibilité (HA)

- Configure la haute disponibilité pour la machine virtuelle nouvellement créée en l'ajoutant à un groupe HA dans Proxmox.
- Assure-toi que la configuration est correcte en supprimant les périphériques non compatibles avec la HA, comme le lecteur DVD.

#### 5. Simulation de Panne et Vérification

- Simule une panne du nœud hébergeant la machine virtuelle en l'arrêtant.
- Vérifie que la VM est automatiquement migrée et redémarrée sur un autre nœud du cluster grâce à la HA.

#### 6. Extraction des Logs

- Utilise la commande `journalctl` pour extraire les logs du processus de haute disponibilité depuis le nœud maître du cluster (celui qui gère la HA).
- Enregistre ces logs dans un fichier texte.

### 🧐 Critères de réussite

Le fichier de logs montre clairement le processus de bascule de la VM vers un autre nœud après la panne.

🚀 À toi de jouer !
