# Evaluation2_ansible

# Déploiement rsyslog, Docker Compose et stack Nginx/PHP/MySQL avec Ansible
Ce dépôt décrit le déploiement automatisé d’une infrastructure basée sur **rsyslog**, **Docker Compose** et une stack **Nginx/PHP/MySQL**, orchestrée depuis une **machine de gestion Ansible** vers une **machine distante**.

---

## Déploiement rsyslog sur la machine distante

- Installation et configuration de `rsyslog` via Ansible.
- Surveillance des événements système (authentification, SSH, services critiques).
- Possibilité de centraliser les logs vers la machine de gestion ou un serveur dédié.
<img width="975" height="263" alt="image" src="https://github.com/user-attachments/assets/54e839ca-cbd8-41b4-a24c-4c65e5dee0d9" />

---

## La journalisation des logs

- Collecte des logs système (ex. `/var/log/syslog`).
- Utilisation d’Ansible pour :
  - lire les dernières lignes de logs,
  - rapatrier les fichiers de logs sur la machine de gestion,
  - faciliter l’analyse et l’audit.
    <img width="975" height="445" alt="image" src="https://github.com/user-attachments/assets/97d9623b-19d9-47b3-81dc-b17294618c03" />


---

## Extrait de journal logs enregistré sur la machine de gestion Ansible

- Les journaux récupérés sont stockés dans un répertoire dédié (par hôte).
- Ils servent de base à :
  - la vérification des déploiements,
  - la détection d’erreurs,
  - la traçabilité des opérations.
<img width="975" height="112" alt="image" src="https://github.com/user-attachments/assets/14d5b8e2-f8b4-4bb0-aa2e-1d178f2fed03" />

---

## Arrêter Docker Compose depuis la machine de gestion Ansible

- Playbook Ansible permettant d’exécuter `docker compose down` sur la machine distante.
- Utilisé pour :
  - arrêter proprement les services,
  - préparer une mise à jour ou une maintenance.
<img width="975" height="368" alt="image" src="https://github.com/user-attachments/assets/cf371738-4eeb-4f5e-93bc-f39accd5874b" />

---

## Redémarrer Docker Compose depuis la machine de gestion Ansible

- Playbook Ansible exécutant `docker compose up -d`.
- Permet :
  - de redémarrer la stack applicative,
  - de valider la bonne prise en compte des modifications.
<img width="975" height="222" alt="image" src="https://github.com/user-attachments/assets/05ead35b-93a0-4878-9119-03c44e0ca8ea" />

---

## Fichiers et répertoires de la machine de gestion Ansible

<img width="398" height="328" alt="image" src="https://github.com/user-attachments/assets/9f4e67df-b6fa-4bc0-9984-a933f0987aed" />

---

## Fichiers générés avec l’application de déploiement Ansible

<img width="550" height="297" alt="image" src="https://github.com/user-attachments/assets/11abc1a3-1a17-450e-83b4-0011f075fb64" />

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
    
<img width="975" height="601" alt="image" src="https://github.com/user-attachments/assets/f3f3a9ab-40d1-4fc5-bf54-5f2308b5b27c" />


---

## Vérification de l’accès SSH

- Accès SSH fonctionnel entre la machine de gestion et la machine distante.
- Utilisé par Ansible pour :
  - exécuter les playbooks,
  - déployer les configurations,
  - récupérer les logs.
    
<img width="975" height="260" alt="image" src="https://github.com/user-attachments/assets/9c12f323-8ae0-4782-96ab-6905c77e285b" />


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
<img width="975" height="644" alt="image" src="https://github.com/user-attachments/assets/07cd3bd9-58e2-45b2-acbf-5b484e16ae09" />

---

Ce projet illustre une chaîne complète : **journalisation**, **gestion des services Docker**, et **déploiement applicatif** entièrement automatisés avec Ansible.
