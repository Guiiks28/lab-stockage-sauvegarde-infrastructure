# Atelier Proxmox Backup Server — Sauvegarde et restauration

## 1. Objectif

Découvrir Proxmox Backup Server (PBS) et son intégration avec Proxmox VE afin de mettre en place une solution dédiée à la sauvegarde des machines virtuelles et des conteneurs.

L'objectif est de comprendre la configuration du stockage, la création d'un datastore, l'exécution des sauvegardes et les opérations de restauration.

## 2. Environnement technique

- **Solution de virtualisation :** Proxmox VE
- **Solution de sauvegarde :** Proxmox Backup Server
- **Stockage :** ZFS
- **Type de sauvegardes :** machines virtuelles et conteneurs
- **Outil de sauvegarde :** Vzdump

## 3. Travaux réalisés

### 3.1 Configuration du stockage

Découverte de la configuration du stockage ZFS destiné à accueillir les données de sauvegarde.

![Configuration du stockage ZFS](01-zfs-storage-configuration.png)

### 3.2 Création du datastore

Création d'un datastore dans Proxmox Backup Server afin d'organiser et de stocker les sauvegardes.

![Création du datastore](02-datastore-creation.png)

### 3.3 Intégration avec Proxmox VE

Ajout de Proxmox Backup Server comme espace de stockage dans Proxmox VE.

- Configuration de la connexion.
- Prise en compte de l'empreinte du certificat.
- Vérification de la communication entre les deux environnements.

![Connexion entre Proxmox VE et PBS](03-proxmox-ve-connection.png)

### 3.4 Configuration des sauvegardes

Découverte de la configuration d'un job de sauvegarde Vzdump dans Proxmox VE.

![Configuration du job Vzdump](04-vzdump-backup-job.png)

### 3.5 Vérification et restauration

Découverte des mécanismes de vérification des sauvegardes et des possibilités de restauration.

- Vérification des sauvegardes disponibles.
- Consultation des options de restauration.
- Restauration d'un conteneur.
- Sauvegarde d'une machine virtuelle et contrôle de sa présence dans le datastore.

![Vérification et options de restauration](05-backup-verification-and-restore-options.png)

![Restauration d'un conteneur](06-container-restore.png)

![Contrôle de la sauvegarde d'une VM dans le datastore](07-virtual-machine-backup-check.png)

## 4. Compétences travaillées

- Découverte de Proxmox Backup Server.
- Configuration d'un stockage ZFS.
- Création et gestion d'un datastore.
- Intégration de PBS avec Proxmox VE.
- Configuration de sauvegardes Vzdump.
- Compréhension des mécanismes de déduplication.
- Découverte des procédures de restauration de VM et de conteneurs.

## 5. Bilan

Cet atelier m'a permis de découvrir une solution de sauvegarde dédiée aux environnements virtualisés et de comprendre son intégration avec Proxmox VE.

J'ai abordé les différentes étapes du cycle de sauvegarde : stockage, datastore, connexion à l'hyperviseur, exécution des sauvegardes et restauration des ressources.
