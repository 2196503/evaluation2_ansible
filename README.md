# evaluation2_ansible
déploiement application  web comprenant nginx, php, mysql

# Déploiement rsyslog, Docker Compose et stack Nginx/PHP/MySQL avec Ansible

Ce dépôt décrit le déploiement automatisé d’une infrastructure basée sur **rsyslog**, **Docker Compose** et une stack **Nginx/PHP/MySQL**, orchestrée depuis une **machine de gestion Ansible** vers une **machine distante**.

---

## Déploiement rsyslog sur la machine distante

- Installation et configuration de `rsyslog` via Ansible.
- Surveillance des événements système (authentification, SSH, services critiques).
- Possibilité de centraliser les logs vers la machine de gestion ou un serveur dédié.

---

## La journalisation des logs

- Collecte des logs système (ex. `/var/log/syslog`).
- Utilisation d’Ansible pour :
  - lire les dernières lignes de logs,
  - rapatrier les fichiers de logs sur la machine de gestion,
  - faciliter l’analyse et l’audit.

---

## Extrait de journal logs enregistré sur la machine de gestion Ansible

- Les journaux récupérés sont stockés dans un répertoire dédié (par hôte).
- Ils servent de base à :
  - la vérification des déploiements,
  - la détection d’erreurs,
  - la traçabilité des opérations.

---

## Arrêter Docker Compose depuis la machine de gestion Ansible

- Playbook Ansible permettant d’exécuter `docker compose down` sur la machine distante.
- Utilisé pour :
  - arrêter proprement les services,
  - préparer une mise à jour ou une maintenance.

---

## Redémarrer Docker Compose depuis la machine de gestion Ansible

- Playbook Ansible exécutant `docker compose up -d`.
- Permet :
  - de redémarrer la stack applicative,
  - de valider la bonne prise en compte des modifications.

---

## Fichiers et répertoires de la machine de gestion Ansible

Exemples de contenus :

- `hosts.yaml` : inventaire des machines.
- Playbooks :
  - `journalisation.yaml`
  - `docker_stop.yaml`
  - `docker_restart.yaml`
- `vars/` : variables (dont secrets chiffrés avec Ansible Vault).
- `logs/` : journaux rapatriés depuis les machines distantes.
- Éventuels rôles (`roles/`) pour rsyslog, Docker, Nginx, etc.

---

## Fichiers générés avec l’application de déploiement Ansible

- Fichiers de configuration rsyslog.
- Fichiers Docker Compose.
- Journaux d’exécution Ansible.
- Fichiers de logs système récupérés.

---

## Machine distante

La machine distante héberge :

- rsyslog configuré.
- Docker + Docker Compose.
- Les conteneurs Nginx, PHP, MySQL.
- Les services exposés (ex. HTTP/HTTPS).

---

## Page web Nginx

- Déploiement d’un site web servi par Nginx.
- Vérification de l’accessibilité via navigateur ou `curl`.
- Permet de valider :
  - le bon fonctionnement de Nginx,
  - la communication avec PHP et éventuellement MySQL.

---

## Vérification de l’accès SSH

- Accès SSH fonctionnel entre la machine de gestion et la machine distante.
- Utilisé par Ansible pour :
  - exécuter les playbooks,
  - déployer les configurations,
  - récupérer les logs.

---

## Déploiement Nginx, PHP, MySQL, Docker Compose et création des fichiers/répertoires via Ansible

- Installation de Docker et Docker Compose.
- Déploiement de la stack :
  - **Nginx** (reverse proxy / serveur web),
  - **PHP** (backend),
  - **MySQL** (base de données).
- Création automatique :
  - des répertoires applicatifs,
  - des fichiers de configuration,
  - des volumes et réseaux Docker nécessaires.

---

Ce projet illustre une chaîne complète : **journalisation**, **gestion des services Docker**, et **déploiement applicatif** entièrement automatisés avec Ansible.
