# Use Case – API Endpoints Overview

## 1. Objective

Fournir une vue unifiée et structurée de toutes les routes de l'API HALO, afin de :

- faciliter le développement frontend et l'intégration avec des services externes,
- centraliser la documentation technique,
- et assurer la cohérence REST à travers tous les modules (auth, alertes, paiements, rapports, IA, etc.).

Ce document fait le lien entre les use cases fonctionnels et leurs implémentations API dans Symfony.

---

## 2. Actors

| Acteur | Description |
|--------|-------------|
| **Frontend React (MUI)** | Consomme les endpoints REST |
| **Admin / Parent / Enfant** | Utilisateurs authentifiés via JWT |
| **Système HALO Backend** | Fournit les endpoints REST |
| **Swagger / API Platform Doc** | Interface de documentation et test des routes |

---

## 3. Preconditions

- L'API Symfony est déployée et fonctionnelle
- L'authentification JWT est opérationnelle
- Les entités (Users, Groups, Contents, Alerts, Reports, Subscriptions, etc.) sont créées
- Les routes sont définies dans `config/routes.yaml` ou via annotations
- Swagger est installé et accessible via `/api/docs`

---

## 4. API Domains & Endpoints

| Domaine | Description | Endpoints principaux |
|---------|-------------|---------------------|
| Authentification | Inscription, connexion, refresh tokens | `/api/register`, `/api/login`, `/api/token/refresh`, `/api/logout` |
| Utilisateurs & Groupes | Gestion du profil et des familles | `/api/users`, `/api/groups`, `/api/groups/{id}` |
| Comptes connectés (OAuth) | Lien avec les plateformes sociales | `/api/accounts`, `/api/accounts/sync` |
| Contenus & Analyse | Synchronisation, analyse IA et scoring | `/api/contents`, `/api/contents/{id}`, `/api/analysis` |
| Alertes & Notifications | Gestion des alertes IA et envoi Mercure | `/api/alerts`, `/api/notifications` |
| Rapports PDF | Génération, téléchargement et archivage | `/api/reports`, `/api/reports/generate`, `/api/reports/{id}/download` |
| Abonnements & Paiements | Flux Stripe, webhooks et historique | `/api/plans`, `/api/stripe/create-session`, `/api/stripe/webhook`, `/api/payments` |
| Administration | Supervision et gestion des comptes | `/api/admin/users`, `/api/admin/groups`, `/api/admin/logs` |
| Système & Monitoring | Logs, health checks et statistiques | `/api/health`, `/api/logs`, `/api/metrics` |

---

## 5. Example Endpoints

### Authentication

```
POST /api/login
→ Body: { "email": "parent@halo.app", "password": "******" }
← 200 OK
{
  "token": "<JWT>",
  "refresh_token": "<REFRESH>"
}
```

### Reports

```
POST /api/reports/generate
→ Body: { "group_id": 5, "period_start": "2025-11-01", "period_end": "2025-11-07" }
← 201 Created
{
  "id": 12,
  "status": "ready",
  "path": "/storage/reports/group_5_2025-11-07.pdf"
}
```

### Stripe Webhook

```
POST /api/stripe/webhook
→ Body: Stripe event JSON
← 200 OK
```

---

## 6. Permissions & Security

| Rôle | Accès | Description |
|------|-------|-------------|
| Parent | REST complet sur son groupe | Peut consulter, générer, et synchroniser |
| Child | Lecture seule sur ses propres contenus | Accès limité aux informations de suivi |
| Admin | Pleins droits (global read/write) | Supervise tous les groupes et comptes |
| Public | Accès uniquement aux routes `auth` et `health` | Pas d'accès aux données privées |

---

## 7. Expected Output

- Documentation Swagger complète et versionnée
- Tests Postman/Swagger validés
- Cohérence des schémas JSON de réponse
- Codes d'erreur normalisés (`400`, `401`, `403`, `404`, `500`)
- Pagination et filtres opérationnels

---

## 8. Postconditions

- L'API est stable et documentée
- Les endpoints sont alignés sur les use cases HALO
- Les rôles et droits sont correctement appliqués
- Le frontend peut consommer les routes sans dépendance externe

---

## 9. Dependencies

- Phase 1 → Authentification & Base Docker
- Phase 3 → Synchronisation et Analyse IA
- Phase 4 → Rapports
- Phase 5 → Stripe et Abonnements
- Phase 8 → Notifications & Emailing

---

## 10. Notes techniques

- **Format de réponse standardisé :**
  ```json
  {
    "success": true,
    "data": {},
    "message": "Opération réussie"
  }
  ```
- **Documentation :** accessible via `/api/docs`
- **Authentification :** Bearer Token (JWT)
- **Versioning :** endpoints versionnés à partir de `/api/v1/...`
- **Pagination :**
  ```
  GET /api/contents?page=2&limit=10
  ```

---

**Projet HALO – Cas d'utilisation : API Endpoints Overview**  
Version : 1.0.0  
Mise à jour : Novembre 2025