# Architecture du projet HALO

Le projet **HALO** est conçu comme une application monolithique moderne, combinant **Symfony 6 (backend)** et **React (frontend)** dans un même environnement.  
L’ensemble est entièrement **conteneurisé avec Docker** et prêt pour le déploiement sur **CleverCloud**.

---

## Structure du projet

```

/halo/
│
├── src/                         # Code backend (Symfony)
│   ├── Controller/              # API REST (routes /api)
│   ├── Entity/                  # Entités Doctrine
│   ├── Repository/              # Requêtes BDD
│   ├── Service/                 # Logique métier (AI, Sync, Stripe, etc.)
│   ├── Security/                # Authentification / JWT / Sessions
│   ├── Message/                 # Messages asynchrones (Messenger)
│   ├── MessageHandler/          # Handlers pour les workers
│   ├── EventListener/           # Écouteurs système et domaine
│   ├── Command/                 # Commandes CLI (CRON / Maintenance)
│   ├── Serializer/              # Présentations JSON standardisées
│   ├── Kernel.php               # Entrée principale du noyau Symfony
│   └── ...
│
├── assets/                      # Frontend React (Vite + Yarn)
│   ├── react/                   # Code React (pages, components, hooks)
│   │   ├── src/
│   │   │   ├── pages/           # Pages principales (Dashboard, Alerts, etc.)
│   │   │   ├── components/      # Composants réutilisables
│   │   │   ├── api/             # Services API (Axios)
│   │   │   ├── context/         # Contexts globaux (Auth, UI, etc.)
│   │   │   ├── styles/          # Thème MUI + CSS global
│   │   │   ├── routes/          # Définition des routes front
│   │   │   └── main.tsx         # Entrée Vite
│   │   ├── index.html
│   │   └── vite.config.js
│   └── images/                  # Logos, icônes, visuels
│
├── config/                      # Configuration Symfony (services, bundles)
│   ├── packages/
│   ├── routes/
│   ├── services.yaml
│   └── messenger.yaml
│
├── docker/                      # Configuration Docker
│   ├── nginx/                   # Configuration du reverse proxy
│   │   └── default.conf
│   ├── php/                     # Dockerfile PHP + extensions
│   │   └── Dockerfile
│   └── mysql/                   # Données persistantes
│       └── data/
│
├── public/                      # Entrée web Symfony (index.php)
│   ├── build/                   # Fichiers compilés du frontend
│   └── index.php
│
├── storage/                     # Fichiers générés (rapports, PDF, factures)
│   ├── reports/
│   ├── invoices/
│   └── temp/
│
├── tests/                       # Tests unitaires et fonctionnels
│
├── .env                         # Variables d'environnement
├── docker-compose.yml            # Définition des conteneurs
├── Makefile                      # Commandes utiles (build, test, run)
├── composer.json                 # Dépendances PHP
├── yarn.lock                     # Dépendances JS
└── README.md

```

---

## Architecture logique

### 1. Backend (Symfony)

Le backend gère :
- L’API REST `/api/*`
- L’authentification par session et OAuth
- La gestion des entités (Users, Groups, Alerts, Reports, etc.)
- L’analyse IA via **Mistral**
- La génération PDF avec **Twig + DomPDF**
- Les abonnements et paiements **Stripe**
- Les envois d’e-mails **Brevo**
- Les notifications en temps réel **Mercure**
- Le stockage de fichiers (local puis **S3**)

Symfony Messenger est utilisé pour le **traitement asynchrone** (analyse IA, rapports, notifications différées).

### 2. Frontend (React + Vite + MUI)

Le frontend React consomme l’API REST Symfony via Axios.
Il inclut :
- Un **Dashboard parent** (alertes, rapports, abonnements)
- Un **espace enfant** simplifié
- Un **système de notifications temps réel (Mercure)**
- Un thème MUI personnalisé (clair / sombre)
- Des composants modulaires réutilisables

### 3. Base de données (MySQL via Docker)

Utilisation d’un conteneur MySQL 8 local :
- Données persistées dans `/docker/mysql/data/`
- Migrations via Doctrine
- Intégration future possible avec PostgreSQL

### 4. Stockage & Cloud

HALO stocke initialement ses fichiers (rapports PDF, factures) dans `/storage/`.
Une future migration vers **S3 (ou MinIO)** est prévue :
- Rapports envoyés automatiquement vers S3
- Lien de téléchargement public/privé
- Compatible avec CleverCloud et AWS IAM

### 5. Temps réel & Messaging

HALO utilise **Symfony Mercure** :
- Pour les notifications parent/enfant
- Pour les mises à jour instantanées d’alertes ou d’abonnements
- Alternative au WebSocket classique (1 direction, simple, scalable)

Le **bus Messenger** complète le système pour le traitement asynchrone (workers).

### 6. Paiements et Abonnements

HALO intègre **Stripe** :
- Paiements via Checkout en mode test
- Webhooks pour synchronisation des abonnements
- Plans : Free, Trial, Pro
- Historique des paiements et factures PDF
- Migration vers un mode réel (Production) prévue dans la phase finale

### 7. E-mails et Communication

Envoi d’e-mails via **Brevo (ex SendinBlue)** :
- D’abord en mode local (Twig + SMTP)
- Puis intégration réelle Brevo API
- Templates pour : vérification email, rapport PDF, expiration d’abonnement

### 8. Intelligence Artificielle (Mistral)

Le moteur IA Mistral est utilisé pour :
- L’analyse sémantique des contenus (harcèlement, propos haineux, etc.)
- Le scoring automatique des messages
- Le déclenchement d’alertes selon la gravité

Traitement délégué aux **workers asynchrones** (Symfony Messenger).

---

## Composants Docker

| Service | Image | Rôle |
|----------|--------|------|
| `app` | PHP-FPM + Symfony | Backend principal |
| `frontend` | Node 18 + Vite | Build React et assets |
| `mysql` | MySQL 8 | Base de données |
| `nginx` | Nginx latest | Reverse proxy HTTP |
| `worker` | PHP CLI | Exécution des tâches Messenger |
| `mercure` | dunglas/mercure | Notifications temps réel |
| `minio` (optionnel) | minio/minio | Stockage S3 local |

---

## Déploiement CleverCloud

Le déploiement utilise :
- Une app PHP (Symfony)
- Une app Node.js (build frontend)
- Une base MySQL managée
- Un bucket S3 (MinIO / AWS)
- Un endpoint Mercure exposé publiquement

CI/CD via **GitHub Actions** :
- Tests + Lint backend & frontend
- Build Docker reproductible
- Déploiement automatique sur merge `main`

---

## Sécurité et conformité

- Hachage des mots de passe : **Argon2id**
- Sessions via cookies sécurisés (HttpOnly)
- Tokens de rafraîchissement gérés en base (`refresh_tokens`)
- Logs dédiés par service (auth, sync, ai, subscriptions)
- Conformité RGPD : suppression / anonymisation des données utilisateurs

---

## Extensions prévues

- Migration complète vers S3
- Export CSV / Excel des rapports
- Statistiques d’utilisation globales
- Multi-environnements (staging / production)
- Supervision des workers et files Messenger

---

Projet HALO – Architecture technique (v1.0.0)
```
