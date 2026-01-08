# Mise en œuvre d'une infrastructure de supervision centralisée sur AWS avec Zabbix

**Projet Académique : Cloud Computing & Big Data**
* **Établissement :** ENSET Mohammedia
* **Année Universitaire :** 2025/2026
* **Encadrant :** Prof. Azeddine KHIAT
* **Étudiant :** AZMI Zakaria

---

## Introduction

Ce projet documente le déploiement d'une solution de monitoring robuste et évolutive hébergée sur le cloud public **AWS**. L'objectif est de superviser un parc informatique hybride (Serveurs Linux et Windows) en utilisant **Zabbix** conteneurisé via Docker.

Cette infrastructure permet de garantir la disponibilité, la performance et la sécurité des services en collectant des métriques en temps réel (CPU, RAM, Disque, Réseau).

---

## Architecture Technique

### 1. Architecture Réseau Globale
La solution est déployée dans la région AWS **us-east-1 (N. Virginia)** au sein d'un VPC dédié. Elle sépare le flux de gestion (accès Internet) du flux de supervision (réseau interne).

* **VPC :** `Projet-Zabbix-vpc` (CIDR `10.0.0.0/16`)
* **Sous-réseau :** Public (ex: `10.0.1.0/24`) avec une **Internet Gateway** pour les accès administrateurs.

![Schéma de l'architecture globale](Architecture_projet.png)
*(Figure 1 : Schéma de l'architecture globale)*

### 2. Dimensionnement des Instances EC2
Le choix des instances a été fait pour respecter les prérequis de charge et de performance dans le cadre du AWS Learner Lab :

| Rôle | OS | Type d'instance | Justification |
| :--- | :--- | :--- | :--- |
| **Serveur Zabbix** | Ubuntu 24.04 | `t3.large` | Recommandé pour supporter la charge Docker, Zabbix Server et MySQL. |
| **Client Linux** | Ubuntu 22.04 | `t3.medium` | Suffisant pour un poste client standard. |
| **Client Windows** | Windows Server 2022 | `t3.large` | Nécessite min. 4Go de RAM pour fluidité. |

### 3. Sécurité (Security Groups)
Des groupes de sécurité stricts filtrent le trafic entrant :

#### `SG-Zabbix-Server` (Serveur)
| Protocole | Port | Source | Description |
| :--- | :--- | :--- | :--- |
| TCP | **80 / 443** | Anywhere | Interface Web (HTTP/HTTPS) |
| TCP | **10051** | Anywhere | Réception des données des agents (Trap) |
| TCP | **22** | My IP / Anywhere | Administration SSH |

#### `SG-Zabbix-Clients` (Clients)
| Protocole | Port | Source | Description |
| :--- | :--- | :--- | :--- |
| TCP | **10050** | SG-Zabbix-Server | Contrôles passifs depuis le serveur Zabbix |
| TCP | **22** | Anywhere | Administration SSH (Linux) |
| TCP | **3389** | Anywhere | Administration RDP (Windows) |

---

## Guide d'Installation et de Déploiement

### Phase 1 : Infrastructure Réseau AWS
1. Créer le VPC `Projet-Zabbix-vpc` avec le bloc CIDR `10.0.0.0/16`.
2. Configurer un sous-réseau public et attacher une **Internet Gateway**.
3. Créer les **Security Groups** selon les règles définies ci-dessus.
4. Lancer les 3 instances EC2 en leur attribuant les bons groupes de sécurité.

### Phase 2 : Déploiement du Serveur Zabbix (Docker)

Connectez-vous en SSH à l'instance **Serveur Zabbix** (Ubuntu) et exécutez les commandes suivantes :

**1. Mise à jour et Installation de Docker**
```bash
# Mise à jour des paquets
sudo apt update && sudo apt upgrade -y

# Installation de Docker et Docker Compose
sudo apt install docker.io docker-compose -y

# Activation de Docker au démarrage
sudo systemctl enable docker --now

# Ajout de l'utilisateur au groupe docker
sudo usermod -aG docker $USER
newgrp docker
```

**2. Lancement de Zabbix avec Docker Compose**
```bash
# Création du répertoire du projet
mkdir -p ~/zabbix && cd ~/zabbix

# Lancement des conteneurs Zabbix
docker-compose up -d
```

