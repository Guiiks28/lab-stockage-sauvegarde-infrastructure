# Atelier Veeam Backup & Replication — Sauvegarde et restauration

## 1. Objectif

Découvrir Veeam Backup & Replication et mettre en œuvre une sauvegarde de données à partir d'un partage réseau.

L'objectif est de comprendre le fonctionnement des dépôts de sauvegarde, la création d'un job, son exécution et la restauration de fichiers.

## 2. Environnement technique

- **Solution :** Veeam Backup & Replication
- **Stockage des sauvegardes :** dépôts SMB et NFS
- **Source :** partage de fichiers réseau
- **Opérations étudiées :** sauvegarde, planification et restauration de fichiers

## 3. Travaux réalisés

### 3.1 Configuration des dépôts de sauvegarde

Découverte et configuration de dépôts réseau destinés à recevoir les sauvegardes.

- Ajout d'un dépôt SMB.
- Ajout d'un dépôt NFS.
- Vérification de leur prise en compte dans l'environnement Veeam.

![Configuration du dépôt SMB](01-smb-repository-configuration.png)

![Configuration du dépôt NFS](02-nfs-repository-configuration.png)

### 3.2 Inventaire et sélection des sources

Identification des ressources disponibles et sélection des données à protéger.

![Inventaire des sources](03-backup-source-inventory.png)

### 3.3 Création d'un job de sauvegarde

Configuration d'un job de sauvegarde de partage de fichiers.

Les paramètres abordés comprennent :

- La sélection des chemins à sauvegarder.
- Le choix du dépôt de destination.
- La définition de la rétention.
- La planification de l'exécution.

![Configuration du job de sauvegarde](04-file-share-backup-job.png)

![Destination et rétention](05-backup-job-retention-and-destination.png)

### 3.4 Exécution de la sauvegarde

Lancement du job et suivi de son exécution afin de vérifier le déroulement de l'opération.

![Exécution de la sauvegarde](06-backup-execution.png)

### 3.5 Restauration de fichiers

Découverte du processus de restauration au niveau fichier.

- Accès aux points de restauration disponibles.
- Sélection des fichiers à récupérer.
- Découverte des options et de la destination de restauration.

![Restauration de fichiers](07-file-level-restore.png)

![Options et résultats de restauration](08-restore-options-and-results.png)

## 4. Compétences travaillées

- Découverte de Veeam Backup & Replication.
- Configuration de dépôts de sauvegarde SMB et NFS.
- Sélection de sources à protéger.
- Création et paramétrage d'un job de sauvegarde.
- Compréhension des paramètres de rétention et de planification.
- Suivi de l'exécution d'une sauvegarde.
- Découverte de la restauration de fichiers.

## 5. Bilan

Cet atelier m'a permis d'aborder le cycle de protection des données avec Veeam Backup & Replication : configuration des dépôts, définition des sauvegardes, exécution des jobs et restauration au niveau fichier.

Il m'a également permis de mieux comprendre l'importance de la rétention et de la capacité à récupérer des données après leur perte.
