# HALO – Plateforme de Supervision Parentale

Bienvenue sur la **documentation officielle du projet HALO** 
HALO est une plateforme de supervision parentale intelligente qui aide les familles à **analyser, comprendre et encadrer les activités numériques des enfants** de manière **sécurisée, éthique et conforme au RGPD**.

---

## Objectif du projet

> Offrir un outil simple et puissant permettant aux parents de suivre les interactions numériques de leurs enfants, d’analyser les risques (harcèlement, propos toxiques, contenus inappropriés), et d’obtenir des rapports clairs et automatisés.

HALO s’appuie sur :
- Une **architecture moderne** (Symfony + React + Docker)
- Une **IA intégrée** (analyse textuelle via Mistral)
- Des **services cloud** (Mercure, Stripe, Brevo, S3)

---

## Architecture

| Couche | Technologie | Description |
|--------|--------------|--------------|
| **Backend** | Symfony 6 (PHP 8.3) | API REST, gestion des entités, sécurité |
| **Frontend** | React + Vite + MUI | Dashboard interactif et responsive |
| **Stockage** | Local → MinIO → AWS S3 | Rapports, factures, pièces jointes |
| **Temps réel** | Mercure | Notifications et alertes instantanées |
| **IA / Analyse** | Mistral API | Détection de contenus problématiques |
| **Paiements** | Stripe | Abonnements et factures |
| **E-mails** | Brevo | Envoi des rapports PDF |
| **CI/CD** | GitHub Actions | Tests, qualité et déploiement CleverCloud |

---

## Roadmap & Phases principales

| Phase | Description | Statut |
|-------|--------------|--------|
| 1 | Environnement Docker + Configuration de base | in progress |
| 2 | Authentification + OAuth (Mock Instagram)| Todo |
| 3 | Gestion des Groupes, Utilisateurs et Alertes| Todo |
| 4 | Génération de Rapports PDF (local)| Todo |
| 5 | Paiements & Abonnements (Stripe Test Mode)| Todo |
| 6 | Notifications (Mercure)| Todo |
| 7 | E-mails (Brevo Sandbox)| Todo |
| 8 | Analyse IA (Mistral + Workers) | Todo |
| 9 | Migration vers S3 / Cloud Storage | Todo |
| 10 | CI/CD + Release v1.0.0 | Todo |

---

## Structure de la documentation

### Partie technique
- [Architecture](Architecture)
- [Setup & Installation](Setup-Installation)
- [Roadmap & Phases](Roadmap-Phases)
- [Développement Standards](Development-Standards)
- [Stockage Local → S3](Storage-System)

### Partie fonctionnelle
- [MLD – Modèle Logique de Données](MLD)
- [Maquettes – Interface & UX (Figma)](Maquettes)
- [API Endpoints (Swagger Overview)](API-Endpoints)
- [Use Cases – Scénarios Utilisateurs](Use-Cases)

### Partie conformité & production
- [Sécurité & RGPD](Security-RGPD)
- [CI/CD & Déploiement CleverCloud](CI-CD)
- [Demo & Présentation Finale](Demo-Presentation)

---

## Ressources externes

- **Diagramme de données (MLD)** : [Voir sur dbdiagram.io](https://dbdiagram.io/d/6819ece35b2fc4582f69e91b)
- **Maquettes Figma** : *(lien à ajouter ici)*
- **Swagger API Docs** : [http://localhost:8080/api/docs](http://localhost:8080/api/docs)
- **Dépôt principal GitHub** : [https://github.com/Moefedaily/halo-app](https://github.com/Moefedaily/halo-app)
