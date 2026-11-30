# Atelier TrueNAS SCALE — Stockage et partage de données

## 1. Objectif

Découvrir et mettre en œuvre les fonctionnalités de stockage de TrueNAS SCALE : création d'un espace de stockage ZFS, gestion des utilisateurs et des datasets, configuration de partages réseau et découverte des snapshots.

L'objectif est de disposer d'un serveur de stockage accessible depuis des machines clientes Windows.

## 2. Environnement technique

- **Solution :** TrueNAS SCALE
- **Virtualisation :** environnement de machines virtuelles
- **Client :** machine virtuelle Windows
- **Stockage :** ZFS
- **Protocoles étudiés :** SMB, NFS et iSCSI

## 3. Travaux réalisés

### 3.1 Installation et configuration réseau

- Installation de TrueNAS SCALE.
- Configuration de la langue et du fuseau horaire.
- Configuration d'une adresse IP statique pour rendre le serveur accessible sur le réseau.

![Configuration réseau](01-network-static-ip.png)

### 3.2 Gestion du stockage ZFS

- Création d'un pool de stockage avec redondance.
- Création d'un dataset pour organiser les données.
- Création d'un utilisateur dédié à l'accès aux partages.

![Création du pool et du dataset](02-zfs-pool-and-dataset.png)

![Création utilisateur](03-user-creation.png)

### 3.3 Configuration d'un partage SMB

- Création d'un partage réseau SMB.
- Configuration de l'accès au partage.
- Vérification de l'accès depuis une machine virtuelle Windows.

![Configuration du partage SMB](04-smb-share-configuration.png)

![Accès depuis le client Windows](05-windows-client-access.png)

### 3.4 Découverte des snapshots ZFS

- Création d'un fichier de test.
- Création d'un snapshot.
- Suppression du fichier de test.
- Manipulations autour du dataset et de son partage.

![Création d'un snapshot](06-zfs-snapshot-creation.png)

![Suppression du fichier et test](07-file-deletion-and-snapshot-test.png)

### 3.5 Découverte du protocole NFS

- Configuration d'un partage NFS.
- Activation du service NFS pour l'utilisation depuis Windows.
- Montage du partage NFS sur le client.

![Configuration NFS](08-nfs-share-configuration.png)

![Montage NFS côté client](09-nfs-client-mount.png)

### 3.6 Expérimentation iSCSI

Réalisation d'un premier essai de configuration iSCSI afin de découvrir le principe du stockage en mode bloc.

Cette partie constitue une expérimentation et non un déploiement iSCSI complet validé.

![Expérimentation iSCSI](10-iscsi-target-experiment.png)

## 4. Compétences travaillées

- Administration d'une solution NAS avec TrueNAS SCALE.
- Gestion du stockage ZFS : pools et datasets.
- Gestion des utilisateurs et des accès.
- Configuration de partages réseau SMB et NFS.
- Vérification de l'accès aux ressources depuis un client Windows.
- Découverte des snapshots et du stockage en mode bloc iSCSI.

## 5. Bilan

Cet atelier m'a permis de découvrir l'administration d'une solution de stockage réseau, de mettre en place des partages accessibles depuis un client Windows et d'aborder différentes méthodes d'accès aux données.

Les manipulations constituent une première mise en pratique des notions de stockage et de partage de ressources dans une infrastructure informatique.
