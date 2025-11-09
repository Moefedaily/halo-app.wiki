# Roadmap & Phases – HALO Project

Ce document présente la **feuille de route complète** du projet HALO (v1.0.0), structurée en **10 grandes phases**.  
Chaque phase regroupe des issues et objectifs livrables correspondant à l’évolution logique du produit, depuis l’initialisation jusqu’à la release finale.

---

## Phase 1 – Environnement & Configuration

**Objectif :** Mettre en place la base technique du projet.

**Contenu :**
- Docker & Docker Compose (PHP, Nginx, MySQL, Node)
- Makefile (build, start, logs, test)
- Configuration Symfony (API, routes, sécurité)
- Configuration React + Vite
- Système d’environnement (`.env`, `.env.local`)

**Issues principales :**
- Issue 1 : Initialisation du projet Symfony
- Issue 2 : Docker Compose (PHP + MySQL + Nginx)
- Issue 3 : Structure React + Vite + MUI

**Livrables :**
- API disponible sur `http://localhost:8080/api`
- Frontend sur `http://localhost:5173`
- Données persistantes MySQL
- Environnement reproductible via Docker

---

## Phase 2 – Authentification & Comptes

**Objectif :** Gérer les utilisateurs et l’authentification via Auth0 (mock au départ).

**Contenu :**
- Système d’authentification JWT (Auth0 mock)
- Rôles : parent, enfant, admin
- Connexion et inscription
- OAuth (mock Instagram)
- Gestion des tokens de rafraîchissement

**Issues principales :**
- Issue 6 : Authentification avec JWT
- Issue 8 : OAuth mock Instagram
- Issue 10 : Synchronisation comptes sociaux (mock)

**Livrables :**
- Authentification opérationnelle
- Simulation connexion via un compte social
- Tokens gérés et rafraîchis automatiquement

---

## Phase 3 – Groupes, Utilisateurs & Alertes

**Objectif :** Gérer les groupes familiaux, leurs membres et les alertes.

**Contenu :**
- Entités `Group`, `User`, `Alert`
- Système d’association parent/enfant
- Création et résolution d’alertes
- Tableaux d’alertes dans le dashboard React

**Issues principales :**
- Issue 11 : Gestion des Groupes & Membres
- Issue 12 : Gestion des Alertes
- Issue 13 : Notifications locales

**Livrables :**
- Groupes créables et modifiables
- Alertes visibles dans le tableau de bord
- Notification visuelle des alertes

---

## Phase 4 – Rapports & PDF

**Objectif :** Générer des rapports hebdomadaires PDF par groupe.

**Contenu :**
- Entité `Report`
- Génération PDF via Twig + DomPDF
- Route `/api/reports/generate`
- Téléchargement `/api/reports/{id}/download`
- Stockage local (préparation migration S3)

**Issues principales :**
- Issue 17 : Génération de rapport PDF
- Issue 18 : Service `ReportService`

**Livrables :**
- Rapport PDF complet stocké localement
- Template professionnel (logo, couleurs, stats)
- Préparation de l’intégration future avec S3

---

## Phase 5 – Paiements & Abonnements

**Objectif :** Intégrer le système d’abonnement Stripe.

**Contenu :**
- Entités `Plan`, `Subscription`, `Payment`
- Paiement via Stripe Checkout (mode test)
- Gestion des statuts (active, trialing, canceled)
- Webhook Stripe
- Commande automatique d’expiration

**Issues principales :**
- Issue 19 : Paiements Stripe
- Issue 20 : Webhook Stripe
- Issue 21 : Gestion automatique des abonnements

**Livrables :**
- Paiement en mode test fonctionnel
- Plans : Free / Trial / Pro
- Expiration automatique + notifications

---

## Phase 6 – Notifications Temps Réel

**Objectif :** Activer les notifications dynamiques via Mercure.

**Contenu :**
- Hub Mercure Docker
- Publication backend (Symfony)
- Abonnement frontend (React)
- Test de notifications (nouvelle alerte, rapport généré)

**Issues principales :**
- Issue 25 : Intégration Mercure
- Issue 26 : Tests Mercure Frontend
- Issue 27 : Validation temps réel

**Livrables :**
- Notifications instantanées entre parent et enfant
- Reconnexion automatique
- Compteur dynamique d’alertes

---

## Phase 7 – E-mails & Communication

**Objectif :** Intégrer l’envoi de rapports PDF par e-mail (Brevo Sandbox).

**Contenu :**
- Intégration API Brevo (ex SendinBlue)
- Template d’e-mails (rapport, alerte, expiration)
- Envoi automatisé après génération PDF
- Gestion d’erreurs (clé invalide, serveur down)

**Issues principales :**
- Issue 28 : Service Mailer Brevo
- Issue 29 : Tests d’envoi (sandbox)

**Livrables :**
- Rapport PDF envoyé par e-mail
- Templates HTML cohérents
- Logs d’envoi sauvegardés

---

## Phase 8 – Analyse IA (Mistral)

**Objectif :** Analyser le contenu des enfants via IA Mistral.

**Contenu :**
- Moteur d’analyse IA (Mistral API)
- Analyse de texte : détection violence / harcèlement / insultes
- Page “Analyse IA” sur le dashboard
- Statistiques et filtres de gravité

**Issues principales :**
- Issue 31 : Intégration Mistral API
- Issue 32 : Analyse hybride (local + IA)
- Issue 33 : Page “Analyse IA” React

**Livrables :**
- Analyses IA visibles sur dashboard
- Filtres et badges de gravité
- Graphiques de répartition

---

## Phase 9 – Stockage S3 & Cloud

**Objectif :** Migrer le stockage local vers S3 (ou MinIO).

**Contenu :**
- Service `StorageService`
- Envoi automatique des fichiers (PDF, factures)
- Configuration S3 (clé, bucket, endpoint)
- Lien de téléchargement public/privé
- Compatibilité CleverCloud / AWS

**Issues principales :**
- Issue 36 : Intégration S3
- Issue 37 : Migration des rapports existants

**Livrables :**
- Fichiers sauvegardés sur S3
- Uploads vérifiés et sécurisés
- Local fallback en cas d’erreur

---

## Phase 10 – CI/CD & Release Finale

**Objectif :** Finaliser, tester et publier le MVP HALO (v1.0.0).

**Contenu :**
- GitHub Actions (tests, lint, build, deploy)
- Déploiement CleverCloud
- Release v1.0.0 + Tag Git
- Préparation démo publique

**Issues principales :**
- Issue 38 : CI/CD GitHub Actions
- Issue 39 : Release 1.0.0 – Livraison finale

**Livrables :**
- Pipeline CI/CD complet
- Code propre et testé
- Démo publique prête pour soutenance

---

## Vue d’ensemble

| Phase | Domaine principal | Statut |
|--------|------------------|---------|
| 1 | Environnement Docker & Setup | En cours |
| 2 | Authentification & Comptes | ToDo |
| 3 | Groupes & Alertes | ToDo |
| 4 | Rapports & PDF | ToDo |
| 5 | Paiements Stripe | ToDo |
| 6 | Notifications (Mercure) | ToDo |
| 7 | E-mails (Brevo) | ToDo |
| 8 | Analyse IA (Mistral) | ToDo |
| 9 | Stockage Cloud (S3) | ToDo |
| 10 | Release & CI/CD | ToDo |

---

Projet HALO – Roadmap complète (v1.0.0)
