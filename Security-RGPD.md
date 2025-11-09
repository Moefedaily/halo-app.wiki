# Sécurité & RGPD

## 1. Objectif

Garantir la **protection, la confidentialité et la conformité légale** des données personnelles gérées par HALO, conformément au **Règlement Général sur la Protection des Données (RGPD)** et aux bonnes pratiques de sécurité applicative.

L’objectif est de :

* sécuriser les échanges (authentification, communication, stockage),
* protéger les données sensibles (enfants, contenus sociaux, alertes),
* assurer la transparence et le contrôle pour les utilisateurs (droits RGPD),
* et fournir une traçabilité complète en cas d’audit.

---

## 2. Périmètre

Ce module couvre :

* Les **données utilisateur** : parents, enfants, administrateurs
* Les **contenus analysés** (réseaux sociaux, textes, images)
* Les **alertes et rapports IA**
* Les **abonnements Stripe** et paiements
* Les **logs et notifications**
* Les **sessions et authentification**

Toutes les données sont stockées dans la base HALO, certaines sont synchronisées avec :

* **Brevo** (e-mails transactionnels)
* **Stripe** (paiements)
* **S3 / MinIO** (rapports PDF et fichiers volumineux)

---

## 3. Mesures de sécurité techniques

| Domaine               | Mesures mises en œuvre                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Authentification**  | JWT sécurisé (HTTPS, expiration courte, refresh tokens), mot de passe haché avec **Argon2id**                |
| **Sessions**          | Cookies `HttpOnly`, `Secure`, `SameSite=Strict` si bascule en mode session                                   |
| **Chiffrement**       | Données sensibles (tokens OAuth, refresh Stripe) chiffrées via `Symfony Encryptor`                           |
| **Transport**         | Toutes les communications passent par **HTTPS (TLS 1.3)**                                                    |
| **Stockage**          | Répertoires `/storage/` et S3 privés, accès via credentials IAM limités                                      |
| **API & CORS**        | Domaines autorisés explicitement (`https://halo-clevercloud.com`), `Access-Control-Allow-Credentials` activé |
| **Logs**              | Fichiers `var/log/` protégés, rotation automatique, pas de données sensibles en clair                        |
| **CI/CD**             | GitHub Actions sans secrets exposés (`secrets.*`), tests qualité et sécurité automatisés                     |
| **Infrastructure**    | Hébergement sur **CleverCloud** avec isolation par container et pare-feu applicatif                          |
| **Notifications**     | Diffusion temps réel via **Mercure Hub sécurisé par JWT**                                                    |
| **Fichiers PDF / S3** | Accès restreint via URLs signées (temporairement valides)                                                    |

---

## 4. Données personnelles et RGPD

### 4.1. Principes

HALO respecte les principes suivants :

* **Finalité** : seules les données nécessaires à la supervision numérique sont collectées.
* **Minimisation** : aucune donnée inutile n’est conservée.
* **Durée limitée** : suppression automatique des données après expiration du compte ou sur demande.
* **Transparence** : chaque parent peut accéder et exporter ses données.
* **Consentement explicite** : les comptes enfants sont ajoutés avec accord parental.
* **Droit à l’oubli** : suppression complète via API ou interface.

---

## 5. Conformité RGPD – Détails

| Droit / Obligation               | Mise en œuvre HALO                                                                 |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| **Droit d’accès**                | Endpoint `/api/users/me` + export JSON des données du compte                       |
| **Droit à la rectification**     | `/api/users/{id}` (PATCH) accessible au parent/admin                               |
| **Droit à l’effacement (oubli)** | `DELETE /api/users/{id}` → suppression en cascade (`contents`, `alerts`, `tokens`) |
| **Portabilité**                  | Export des données via `/api/export` (CSV/JSON)                                    |
| **Consentement parental**        | Validation parent → enfant (relation `groups` + `users`)                           |
| **Registre des traitements**     | Document interne mis à jour à chaque version                                       |
| **Conservation limitée**         | Suppression automatique après 12 mois d’inactivité                                 |
| **Notification de violation**    | Système d’alerte admin (Issue 37 – System Monitoring)                              |
| **Logs anonymisés**              | Aucune adresse IP complète stockée                                                 |

---

## 6. Données sensibles

| Type de donnée             | Traitement                           | Sécurité                                    |
| -------------------------- | ------------------------------------ | ------------------------------------------- |
| **Identité (nom, e-mail)** | Stockage en base `users`             | Hachage des mots de passe (Argon2id)        |
| **Contenus sociaux**       | Analyse IA + stockage temporaire     | Suppression après 60 jours ou anonymisation |
| **Alertes**                | Données comportementales             | Aucune info personnelle directe             |
| **Paiements**              | Stripe (données déléguées)           | HALO ne stocke aucun numéro de carte        |
| **Rapports PDF**           | Contiennent statistiques anonymisées | Accès restreint (parent + admin)            |

---

## 7. Liens avec les Phases du Projet

| Phase         | Élément lié                | Description                                       |
| ------------- | -------------------------- | ------------------------------------------------- |
| **Phase 1**   | Authentification & JWT     | Sécurité applicative et hachage des mots de passe |
| **Phase 3**   | Groupes & rôles            | Gestion du consentement parental                  |
| **Phase 4**   | Synchronisation de contenu | Contrôle des données enfants                      |
| **Phase 5–6** | IA & Alertes               | Données sensibles analysées et anonymisées        |
| **Phase 7**   | Rapports PDF               | Fichiers générés chiffrés avant stockage          |
| **Phase 8**   | Notifications & E-mails    | Brevo → Données minimisées (e-mail + prénom)      |
| **Phase 9**   | Paiements Stripe           | Données financières externalisées                 |
| **Phase 10**  | CI/CD & Monitoring         | Audits, logs et sécurité déploiement              |

---

## 8. Endpoints liés à la sécurité

```
POST   /api/login
POST   /api/logout
GET    /api/me
DELETE /api/users/{id}
GET    /api/export
PATCH  /api/users/{id}
GET    /.well-known/mercure (JWT protected)
```

---

## 9. Logs et supervision

* `security.log` → tentatives d’accès non autorisées
* `subscriptions.log` → actions d’expiration et changement de plan
* `alerts.log` → détections IA critiques
* `brevo.log` → suivi des envois d’e-mails
* `access.log` (CleverCloud) → suivi HTTP anonymisé

Les logs sont **nettoyés automatiquement tous les 90 jours**.

---

## 10. Plan de continuité et sauvegardes

* Sauvegardes automatiques quotidiennes (base + fichiers)
* Restauration complète testée mensuellement
* Export S3 chiffré (`AES-256`) vers stockage de secours
* Accès restreint aux clés IAM (admin uniquement)

---

## 11. Dépendances et Références

* Issue 8 – Authentification & JWT
* Issue 10 – Synchronisation de contenu
* Issue 19 – Paiement Stripe
* Issue 28 – Email Brevo
* Issue 33 – CleverCloud Deployment
* Issue 37 – System Monitoring
* Phase 10 – Documentation & conformité finale

---

## 12. Définition de Done

* Toutes les communications passent en HTTPS
* Les données sensibles sont chiffrées ou anonymisées
* Les utilisateurs peuvent exercer leurs droits RGPD
* Les fichiers et rapports sont stockés sur S3 de manière sécurisée
* Le système est auditable, conforme et traçable

---

Projet HALO – **Sécurité & RGPD**
Version : 1.0.0
Mise à jour : Novembre 2025