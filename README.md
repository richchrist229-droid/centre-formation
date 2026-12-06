# Centre de formation : gestion des étudiants et des formations

Application web de gestion pour un établissement de formation : étudiants, formations et inscriptions, avec recherche multicritère et tableau de bord statistique.

Projet réalisé à l'**ISGG (Abomey-Calavi)**, Licence en Systèmes Informatiques et Logiciels (SIL), 3e année, année académique 2026-2027.
Sujet 1, niveau intermédiaire.

> **Rapport complet du projet :** [docs/Rapport_Projet_Gestion_Centre_Formation.pdf](docs/Rapport_Projet_Gestion_Centre_Formation.pdf)

## Équipe

- AGUIAH-DAHO Rich-christ
- AKPLOGAN Lize
- SANGA Kyrielle
- KOUAGOU Wilson
- ZOGLOBOSSOU Jude Junior

## Fonctionnalités

- Gestion des étudiants : ajout, consultation, modification, suppression
- Gestion des formations : ajout, consultation, modification, suppression
- Gestion des inscriptions : inscrire un étudiant à une formation, suivre et modifier le statut
- Recherche multicritère et pagination (nom, sexe, formation, statut)
- Tableau de bord statistique avec graphiques
- Validation des données côté serveur

## Technologies

| Partie | Technologies |
|---|---|
| Backend (`backend/`) | Laravel 12, PHP 8.2+, MySQL, API REST |
| Frontend (`frontend/`) | React, Vite, Axios, React Router, Recharts |

## Structure du dépôt

```
centre-formation/
├── backend/    API REST Laravel
├── frontend/   Interface React
├── docs/       Rapport de projet (PDF)
└── README.md
```

Ce dépôt regroupe les anciens dépôts `centre-formation-backend` et `centre-formation-frontend`, dont l'historique des commits a été conservé.

## Installation

### Prérequis

PHP 8.2+, Composer, MySQL, Node.js 18+, Git.

### 1. Récupérer le projet

```bash
git clone https://github.com/richchrist229-droid/centre-formation.git
cd centre-formation
```

### 2. Lancer le backend (API)

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```

Crée une base MySQL nommée `centre_de_formation`, puis modifie ces lignes dans `backend/.env` (le fichier d'exemple utilise SQLite par défaut) :

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=centre_de_formation
DB_USERNAME=root
DB_PASSWORD=
```

Puis :

```bash
php artisan migrate --seed
php artisan serve
```

L'API répond sur http://127.0.0.1:8000/api

### 3. Lancer le frontend

Dans un second terminal, à partir de la racine du dépôt :

```bash
cd frontend
npm install
npm run dev
```

Ouvre http://localhost:5173. L'adresse de l'API est définie dans `frontend/src/api.js`.

## Routes principales de l'API

| Méthode | URL | Description |
|---|---|---|
| GET, POST | `/api/students` | Lister, ajouter un étudiant |
| GET, PUT, DELETE | `/api/students/{id}` | Consulter, modifier, supprimer |
| GET, POST | `/api/formations` | Lister, ajouter une formation |
| GET, PUT, DELETE | `/api/formations/{id}` | Consulter, modifier, supprimer |
| GET, POST | `/api/inscriptions` | Lister, inscrire un étudiant |
| PUT, DELETE | `/api/inscriptions/{id}` | Modifier le statut, supprimer |
| GET | `/api/stats` | Statistiques du tableau de bord |

## Travail en équipe

- La branche `main` contient la version stable.
- Chaque membre travaille sur sa propre branche (par exemple `feature/authentification`).
- Les modifications sont proposées par Pull Request, relues, puis fusionnées dans `main`.
- Chaque membre configure son identité Git (nom et email) sur son ordinateur.

## Documentation

Le rapport PDF (dans `docs/`) décrit l'analyse, la conception, la réalisation et les tests. Il a été rédigé avant le regroupement des deux dépôts : pour l'installation, ce README fait foi à la place des annexes A et B du rapport.

## Évolutions prévues

- Authentification et rôles avec Laravel Sanctum
- Interface plus riche : Tailwind CSS, animations, mode sombre, affichage mobile
- Suivi des paiements, présences et notes
- Exports PDF et Excel
- Tests automatisés et déploiement en ligne
