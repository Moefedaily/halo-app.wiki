# HALO – Use Cases Overview

Ce document présente l’ensemble des **cas d’utilisation fonctionnels (Use Cases)** du projet HALO.  
Chaque use case décrit un scénario utilisateur précis, depuis l’action initiale jusqu’à la réaction du système (backend, base de données, notifications, etc.).

L’objectif est de **relier la vision métier du projet** à sa **réalité technique** :
- Quelles actions les utilisateurs peuvent effectuer ?
- Comment les services (OAuth, AI, Rapports, Stripe, Mercure) s’articulent-ils ?
- Quelles entités et routes sont impliquées à chaque étape ?

---

## 1. Objectifs des Use Cases

Les pages de cas d’utilisation permettent de :

1. **Documenter clairement les scénarios métiers**
   - Identifier les acteurs
   - Décrire le comportement attendu

2. **Assurer la cohérence entre le frontend, le backend et la base de données**
   - Relier chaque action utilisateur à un service et à des entités (MLD)

3. **Faciliter la validation fonctionnelle**
   - Utilisées comme base de test fonctionnel et de QA
   - Référencées dans le cahier de tests et la soutenance

---

## 2. Principaux acteurs

| Acteur | Description | Exemples d’actions |
|--------|--------------|-------------------|
| **Parent** | Utilisateur principal, gère le groupe familial | Connecte les comptes, consulte les rapports, gère les alertes |
| **Child** | Compte surveillé, lié à un parent | Partage les accès réseaux sociaux, reçoit alertes ou restrictions |
| **Admin** | Compte système (interne HALO) | Supervise, gère les plans, les utilisateurs, les rapports |
| **Système HALO** | Composant applicatif | Génère rapports, envoie notifications, synchronise contenu |

---

## 3. Liste des Use Cases

| Cas d’utilisation | Description | Statut |
|--------------------|--------------|--------|
| [Parent Dashboard](./Parent-Dashboard) | Tableau de bord principal : alertes, contenus, rapports | Défini |
| [Child Monitoring](./Child-Monitoring) | Gestion et suivi des comptes enfants | Défini |
| [Reports Generation](./Reports-Generation) | Génération de rapports PDF hebdomadaires | Défini |
| [Subscription Flow](./Subscription-Flow) | Cycle de vie complet des abonnements (Stripe + Free plan) | Défini |
| [Notification Flow](./Notification-Flow) | Gestion des alertes temps réel (Mercure + fallback email) | Défini |
| [AI Analysis (Mistral Integration)](./AI-Analysis) | Analyse des contenus via Mistral (texte, image, score de risque, intégration backend + mock initial) | Défini |
| [OAuth Accounts](./OAuth-Accounts) | Connexion et synchronisation des comptes sociaux (mock puis réel) | Défini |
| [Content Synchronization (Instagram Mock)](./Content-Synchronization) | Fetch and synchronize social content (mock or real API) into HALO for AI analysis | Défini |
| [Admin Panel](./Admin-Panel) | Interface et fonctionnalités administrateur | Défini |

---

## 4. Structure d’un Use Case

Chaque page suit la même trame standardisée :

| Section | Contenu |
|----------|----------|
| **1. Objective** | Finalité du cas d’utilisation |
| **2. Actors** | Liste des utilisateurs impliqués |
| **3. Preconditions** | Conditions nécessaires avant démarrage |
| **4. Main Scenario** | Étapes principales du flux nominal |
| **5. Alternative Flows** | Cas d’erreurs, exceptions, re-tentatives |
| **6. Linked Entities** | Tables du MLD associées |
| **7. Linked Endpoints** | Routes API concernées |
| **8. Expected Output** | Résultat attendu côté système |
| **9. Postconditions** | État du système après exécution |
| **10. Dependencies** | Issues, phases ou services reliés |

---

## 5. Correspondance avec les Phases du Roadmap

| Phase | Use Cases associés |
|--------|-------------------|
| Phase 1 – Setup technique | Aucun (infrastructure) |
| Phase 2 – Auth & Groupes | OAuth Accounts, Child Monitoring |
| Phase 3 – Contenu & Alertes | Parent Dashboard, Notification Flow |
| Phase 4 – Rapports | Reports Generation |
| Phase 5 – Paiements & Abonnements | Subscription Flow |
| Phase 6 – Notifications réelles | Notification Flow |
| Phase 9 – Analyse IA (Mistral) | Parent Dashboard (extension future) |
| Phase 10 – Finalisation | Admin Panel, Release 1.0.0 |

---

## 6. Relations avec le MLD et les Endpoints

Chaque Use Case se connecte directement à :
- Les **entités** définies dans le [Modèle Logique de Données (MLD)](./MLD)
- Les **routes REST API** décrites dans [Endpoints](./Endpoints)
- Les **phases** du [Roadmap fonctionnel](./Roadmap-Phases)

Exemple :
```

Use Case: Reports Generation
→ Entity: reports
→ Endpoint: POST /api/reports/generate
→ Service: ReportService
→ Output: PDF + S3 URL

```

---

## 7. Liens utiles

- [MLD – Modèle Logique de Données](./MLD)
- [Endpoints – API Reference](./Endpoints)
- [Architecture technique](./Architecture)
- [Roadmap & Phases](./Roadmap-Phases)
- [Stockage Local → S3](./Storage-System)

---

Projet HALO – Documentation fonctionnelle  
Version : 1.0.0  
Mise à jour : Novembre 2025
