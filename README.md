# LAB - Infrastructure de stockage et stratégie de sauvegarde

## Présentation

Travaux pratiques réalisés dans le cadre de ma formation en Administration d'Infrastructures Sécurisées (AIS).

Ce laboratoire porte sur la mise en place de solutions de stockage réseau et de sauvegarde, avec pour objectif de comprendre comment protéger les données, organiser leur stockage et assurer leur restauration en cas d'incident.

Les manipulations s'articulent autour de trois solutions :

- **TrueNAS SCALE** : administration du stockage, gestion des pools ZFS, datasets et partages réseau.
- **Veeam Backup & Replication** : configuration des dépôts, création de jobs de sauvegarde et restauration de fichiers.
- **Proxmox Backup Server** : centralisation des sauvegardes de machines virtuelles et conteneurs, vérification d'intégrité et restauration.

## Environnement technique

| Composant | Technologie |
|---|---|
| Stockage réseau | TrueNAS SCALE |
| Système de fichiers | ZFS |
| Protocoles | SMB / CIFS, NFS, iSCSI |
| Sauvegarde | Veeam Backup & Replication |
| Sauvegarde virtualisée | Proxmox Backup Server |
| Hyperviseur | Proxmox VE |
| Machines clientes | Windows / Linux |
| Réseau | TCP/IP, adressage IPv4 |

## Travaux réalisés

### 1. Stockage réseau — TrueNAS SCALE

- Installation et configuration initiale de TrueNAS.
- Configuration d'une adresse IP statique.
- Création d'un pool de stockage ZFS et de datasets.
- Création d'utilisateurs et gestion des accès.
- Configuration de partages SMB et NFS.
- Connexion et vérification des partages depuis Windows.
- Création et manipulation de snapshots.
- Première configuration d'une cible iSCSI.

**Objectif :** mettre à disposition un espace de stockage réseau accessible par plusieurs systèmes et comprendre les mécanismes de protection des données.

### 2. Sauvegarde centralisée — Veeam Backup & Replication

- Découverte de l'architecture et des composants Veeam.
- Configuration de dépôts de sauvegarde locaux et réseau.
- Intégration de partages SMB et NFS.
- Déclaration des sources à sauvegarder dans l'inventaire.
- Création et paramétrage de jobs de sauvegarde.
- Configuration des planifications et politiques de rétention.
- Exécution et suivi des tâches de sauvegarde.
- Restauration de fichiers et étude des possibilités de restauration de machines virtuelles.

**Objectif :** mettre en œuvre une stratégie de sauvegarde et vérifier la capacité à récupérer les données après un incident.

### 3. Sauvegarde des environnements virtualisés — Proxmox Backup Server

- Découverte de l'architecture Proxmox Backup Server.
- Configuration d'un stockage ZFS.
- Création d'un datastore dédié aux sauvegardes.
- Connexion de PBS à Proxmox VE.
- Configuration de la relation entre hyperviseur et serveur de sauvegarde.
- Création et exécution de jobs de sauvegarde de conteneurs et de machines virtuelles.
- Vérification de l'intégrité des sauvegardes.
- Étude de la déduplication, de la compression et de la protection des sauvegardes.
- Restauration complète et récupération de fichiers.

**Objectif :** externaliser le stockage des sauvegardes de l'hyperviseur et valider leur exploitabilité.

## Compétences techniques abordées

- Stockage réseau et architectures DAS / NAS / SAN.
- RAID et organisation du stockage.
- ZFS, pools et datasets.
- Partages SMB / NFS et stockage bloc iSCSI.
- Sauvegardes complètes et incrémentielles.
- Rétention et planification des sauvegardes.
- Déduplication et compression.
- Snapshots et restauration.
- Vérification d'intégrité.
- PRA / PCA, RPO / RTO et stratégie 3-2-1.

## Ateliers documentés

| Atelier | Contenu |
|---|---|
| [TrueNAS SCALE](truenas/README.md) | Stockage ZFS, datasets, partages SMB/NFS, snapshots |
| [Veeam Backup & Replication](veeam/README.md) | Dépôts SMB/NFS, jobs de sauvegarde, restauration de fichiers |
| [Proxmox Backup Server](proxmox-backup-server/README.md) | Datastore, intégration Proxmox VE, sauvegarde et restauration |

## Compétences abordées

- Administration de solutions de stockage réseau
- Gestion du stockage ZFS
- Protocoles SMB, NFS et découverte d'iSCSI
- Configuration de solutions de sauvegarde
- Gestion des jobs et de la rétention
- Restauration de fichiers, machines virtuelles et conteneurs
- Continuité et protection des données
