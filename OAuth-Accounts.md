# Use Case – Authentication & OAuth (Auth0 + Instagram)

## 1. Objective

Mettre en place un système d’authentification **sécurisé et extensible**, basé sur **Auth0** (mock au départ, puis connexion réelle).  
Ce mécanisme permet la connexion des **parents** et **enfants**, ainsi que la **liaison de comptes sociaux** (ex. Instagram) via OAuth.

L’objectif est de garantir une gestion unifiée des sessions, avec support des **refresh tokens**, et une base solide pour l’intégration d’autres fournisseurs à l’avenir (TikTok, Facebook...).

---

## 2. Actors

| Acteur | Description |
|--------|--------------|
| **Parent / Enfant** | Utilisateur se connectant à HALO via Auth0 |
| **Auth0** | Fournisseur d’identité externe (mock → réel) |
| **Système HALO** | Vérifie et stocke les tokens, gère les sessions |
| **Instagram** | Fournisseur social connecté via OAuth (API Graph) |

---

## 3. Preconditions

- Auth0 est configuré dans le projet :
  - Domaine, client ID et secret (mock → réel)
  - Callback URL : `https://halo.app/auth/callback`
- Les entités `users`, `refresh_tokens` et `accounts` existent dans la base.  
- Le frontend React utilise **Auth0 SDK** (`@auth0/auth0-react`).  
- Le **backend** expose `/api/auth/callback` et `/api/auth/refresh`.  
- Les tests initiaux utilisent le **mock Auth0 provider** (local JSON).  

---

## 4. Main Scenario (Nominal Flow)

| Étape | Action utilisateur | Réaction du système |
|-------|--------------------|---------------------|
| 1 | L’utilisateur clique sur “Se connecter” | Redirection vers Auth0 Login |
| 2 | Auth0 (mock ou réel) authentifie l’utilisateur | Retourne `id_token` et `access_token` |
| 3 | HALO reçoit le callback (`/api/auth/callback`) | Vérifie la signature et extrait le profil |
| 4 | HALO crée ou met à jour l’utilisateur en base | `users.email` / `users.role` |
| 5 | Un `refresh_token` est généré et stocké | Table `refresh_tokens` |
| 6 | Le frontend reçoit le JWT d’accès HALO | Stocké dans `localStorage` (durée courte) |
| 7 | L’utilisateur accède au dashboard | Session active, informations chargées |
| 8 | En cas d’expiration, un nouveau token est émis | `/api/auth/refresh` |

---

## 5. Alternative Flows

| Cas | Description | Comportement |
|------|--------------|--------------|
| Auth0 indisponible | Mock activé localement | Connexion via `mock/auth.json` |
| Token expiré | Refresh automatique | `POST /api/auth/refresh` → nouveau JWT |
| Callback invalide | Token mal signé ou expiré | Retour erreur 401 |
| Compte supprimé | User introuvable en base | Retour 404 + redirection Login |
| Auth Instagram échoue | Code OAuth invalide | Message clair + possibilité de réessayer |

---

## 6. Linked Entities

| Entité | Description |
|---------|--------------|
| `users` | Identité de l’utilisateur local (parent/enfant/admin) |
| `refresh_tokens` | Gestion des sessions longue durée |
| `accounts` | Comptes sociaux liés (ex. Instagram) |
| `groups` | Famille associée à l’utilisateur |
| `notifications` | Messages système (connexion, erreurs) |

---

## 7. Linked Endpoints

```

GET    /api/auth/login
GET    /api/auth/callback
POST   /api/auth/refresh
GET    /api/auth/logout
GET    /api/accounts/oauth/instagram
GET    /api/accounts/oauth/callback

````

---

## 8. Expected Output

- Un utilisateur peut :
  - Se connecter via Auth0 (mock → réel)
  - Recevoir un JWT d’accès HALO + refresh token
  - Voir son profil synchronisé dans la base
  - Connecter un compte Instagram via OAuth
- Le backend :
  - Crée/Met à jour l’utilisateur
  - Gère les tokens d’accès et de rafraîchissement
  - Enregistre les connexions dans `accounts`
- Le frontend :
  - Affiche les informations utilisateur
  - Redirige automatiquement après login/logout
  - Rafraîchit silencieusement le JWT en cas d’expiration

---

## 9. Postconditions

- L’utilisateur est authentifié et autorisé.  
- Son profil est stocké en base et lié à un groupe.  
- Le `refresh_token` est valide et non révoqué.  
- Le compte Instagram peut être lié (table `accounts`).  
- Le backend sait régénérer un token d’accès sans relogin.  

---

## 10. Dependencies

- Phase 1 – Authentification basique opérationnelle  
- Phase 2 – OAuth Mock (Instagram) + Refresh tokens  
- Phase 3 – Comptes connectés et synchronisation  
- Issue 8 – OAuth Service / Mock Adapter  
- Issue 10 – AccountSyncService + Token Refresh  

---

## 11. Notes techniques
- **Auth0 Mock :** JSON local (phase initiale)
```json
  {
    "sub": "auth0|mockuser123",
    "email": "parent@halo.app",
    "name": "Parent Mock",
    "role": "parent"
  }
```
* **Auth0 Réel :**
  * Domaine : `halo.eu.auth0.com`
  * Callback : `/api/auth/callback`
  * Algorithme : RS256
  * Scopes : `openid profile email offline_access`
* **Instagram OAuth :**
  * Endpoint : `https://api.instagram.com/oauth/authorize`
  * Permissions : `user_profile, user_media`
  * Refresh : via `/oauth/access_token`
* **Token Rotation :**
  * Access : 15 min
  * Refresh : 30 jours
  * Stockage sécurisé (table `refresh_tokens`)

---

## 12. Example Tokens
```json
{
  "access_token": "eyJhbGciOi...",
  "refresh_token": "dGhpcy1pcy1hLXJlZnJlc2gtdG9rZW4=",
  "expires_in": 900,
  "token_type": "Bearer"
}
```

---

## 13. Future Extensions

* Support multi-provider : TikTok, Facebook, YouTube
* Authentification à deux facteurs (2FA)
* Permissions par rôle avancées (RBAC)
* Gestion des connexions simultanées multi-appareils
* Détection d’activité suspecte (géolocalisation, IP)

---

Projet HALO – Cas d’utilisation : Authentication & OAuth (Auth0 + Instagram)
Version : 1.0.0
Mise à jour : Novembre 2025