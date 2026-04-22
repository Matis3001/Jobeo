# 💻 Jobeo — Application web fullstack de gestion de stages

> Plateforme web de gestion de stages et d'offres d'emploi pour étudiants, pilotes de promo et administrateurs — développée en PHP 8.2 avec une architecture MVC.

---

## 👥 Équipe

Projet réalisé en équipe de 3 dans le cadre de la formation ingénieur au **CESI** :
- **Matis Lavignac**
- **Arthur Duret**
- **Baptiste Ceccaldi**

---

## 🎯 Description

**Jobeo** est une application web complète permettant de gérer le cycle de vie des stages étudiants :
- Consultation et recherche d'offres d'emploi/stage
- Dépôt de candidatures (CV + lettre de motivation)
- Gestion des entreprises partenaires
- Administration des utilisateurs avec **3 rôles distincts**

---

## 👤 Rôles utilisateurs

| Rôle | Droits |
|---|---|
| **Étudiant** | Consulter les offres, postuler, gérer ses favoris |
| **Pilote** | Créer des comptes étudiants, suivre leurs candidatures |
| **Admin** | Gestion complète des utilisateurs, offres et entreprises |

---

## 🛠️ Stack technique

| Technologie | Usage |
|---|---|
| PHP 8.2 | Backend (architecture MVC) |
| MySQL | Base de données |
| HTML5 / CSS3 | Frontend (vanilla, sans framework) |
| JavaScript | Interactions dynamiques (AJAX, favoris) |
| PHPUnit | Tests unitaires |
| Git / GitHub | Versionnement |
| Apache / XAMPP | Serveur local HTTPS |

---

## 🏗️ Architecture MVC

```
Projet-Web/
├── public/
│   ├── index.php         ← Point d'entrée unique (front controller)
│   ├── css/
│   └── images/
├── controleurs/          ← Logique métier
├── modeles/              ← Accès base de données (PDO)
├── vues/
│   └── partials/         ← header.php, footer.php
├── helper/
│   └── csrf.php          ← Protection CSRF
└── db.php                ← Connexion base de données
```

---

## 🔒 Sécurité

- Requêtes préparées **PDO** (protection injection SQL)
- Hashage des mots de passe (`password_hash` / `password_verify`)
- Tokens **CSRF** sur tous les formulaires POST
- Échappement des sorties (`htmlspecialchars`)
- Contrôle d'accès par rôle sur chaque route sensible
- Déploiement **HTTPS** local avec certificat SSL

---

## ✅ Tests unitaires

10 tests PHPUnit sur base **SQLite en mémoire** :

```
✔ testFindByEmailRetourneFalseSiInexistant
✔ testCreerEtTrouverParEmail
✔ testMotDePasseEstHashe
✔ testFindById
✔ testUpdate
✔ testDelete
✔ testFindAllEtudiants
✔ testPiloteAAcces
✔ testAdminAAcces
✔ testEtudiantNaPasAcces
```

---

## 🚀 Lancer le projet

### Prérequis
- [XAMPP](https://www.apachefriends.org/) (Apache + MySQL + PHP 8.2)
- PHP Composer (pour PHPUnit)

### Installation
```bash
# 1. Cloner le repo dans le dossier htdocs de XAMPP
git clone https://github.com/Matis3001/Jobeo

# 2. Importer la base de données
# Ouvrir phpMyAdmin → importer le fichier jobeo.sql

# 3. Configurer le vhost dans Apache (jobeo.local)
# 4. Accéder à https://jobeo.local
```

---

## 🧠 Compétences mobilisées

- Architecture MVC en PHP orienté objet
- Sécurité web (CSRF, PDO, hashage)
- Tests unitaires (PHPUnit)
- Gestion de version (Git/GitHub)
- Travail collaboratif

---

## 📸 Screenshots

> *À venir*

---

*Projet réalisé dans le cadre de la formation Diplôme d'Ingénieur — CESI (fév. 2026 – avr. 2026)*
