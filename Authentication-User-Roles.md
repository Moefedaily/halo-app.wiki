# Use Case – Authentication & User Roles

## 1. Objective

Assurer une **authentification sécurisée** et une **gestion des rôles utilisateurs** au sein du système HALO.
Ce module gère la connexion, l’inscription, le rafraîchissement des tokens JWT, et la répartition logique des permissions (parent, enfant, administrateur).

L’objectif principal est de garantir une **sécurité centralisée**, une **séparation claire des droits** et une **intégration fluide** avec les autres modules (Groupes, OAuth, Notifications, Rapports…).

---

## 2. Actors

| Acteur              | Description                                                                    |
| ------------------- | ------------------------------------------------------------------------------ |
| **Parent**          | Utilisateur principal, responsable du groupe familial                          |
| **Child**           | Compte surveillé associé à un parent                                           |
| **Admin**           | Compte interne de supervision et gestion technique                             |
| **System HALO**     | API responsable de l’authentification et des tokens                            |
| **Auth0 (à venir)** | Fournisseur d’identité externe pour les connexions sociales (phase ultérieure) |

---

## 3. Preconditions

* L’utilisateur dispose d’un compte valide (`users.email`, `users.password`)
* Le rôle (`user_role`) est défini lors de la création (parent, child, admin)
* La base de données contient au moins un plan par défaut (`Free`)
* Le service JWT (`lexik/jwt-authentication-bundle`) est configuré
* Les routes `/api/login` et `/api/token/refresh` sont opérationnelles

---

## 4. Main Scenario (Nominal Flow)

| Étape | Action de l’utilisateur                                           | Réaction du système                                            |
| ----- | ----------------------------------------------------------------- | -------------------------------------------------------------- |
| 1     | L’utilisateur s’inscrit via `/api/register`                       | Création du compte dans `users` avec rôle et groupe par défaut |
| 2     | Il se connecte via `/api/login`                                   | Vérification des identifiants + génération JWT + refresh token |
| 3     | Le système renvoie l’access token et le refresh token             | Stockage du refresh token dans `refresh_tokens`                |
| 4     | L’utilisateur accède à ses données `/api/me`                      | Retourne le profil, rôle, groupe et statut                     |
| 5     | À l’expiration du token, le frontend appelle `/api/token/refresh` | Nouveau JWT délivré sans reconnexion                           |
| 6     | En cas de déconnexion, le frontend appelle `/api/logout`          | Refresh token révoqué en base                                  |
| 7     | Le rôle détermine les autorisations d’accès aux endpoints         | Middleware de sécurité (voters / firewall)                     |

---

## 5. Alternative Flows

| Cas                                    | Description                                    | Comportement                                 |
| -------------------------------------- | ---------------------------------------------- | -------------------------------------------- |
| Identifiants invalides                 | Mauvais email ou mot de passe                  | 401 Unauthorized                             |
| Compte désactivé (`status = inactive`) | L’utilisateur ne peut pas se connecter         | Message d’erreur personnalisé                |
| Refresh token expiré                   | Le token n’est plus valide                     | Reconnexion complète requise                 |
| Rôle non autorisé                      | Un enfant tente d’accéder à un endpoint parent | 403 Forbidden                                |
| Session multiple                       | Connexion depuis un autre appareil             | Ancien refresh token révoqué automatiquement |

---

## 6. Linked Entities

| Entité           | Description                                              |
| ---------------- | -------------------------------------------------------- |
| `users`          | Table principale des comptes HALO                        |
| `groups`         | Regroupe les utilisateurs par famille ou organisation    |
| `refresh_tokens` | Gestion des tokens JWT longue durée                      |
| `notifications`  | Envoi d’alertes système liées à la connexion             |
| `plans`          | Plan par défaut attribué au groupe lors de l’inscription |

---

## 7. Linked Endpoints

```
POST   /api/register
POST   /api/login
POST   /api/logout
POST   /api/token/refresh
GET    /api/me
PATCH  /api/users/{id}     (admin only)
GET    /api/users          (admin only)
```

---

## 8. Expected Output

* Authentification complète par JWT + Refresh Token
* Séparation claire des rôles :

  * **Parent** → accès complet au dashboard et rapports
  * **Child** → accès restreint à ses propres contenus
  * **Admin** → supervision et maintenance globale
* Révocation propre des tokens lors de la déconnexion
* Gestion centralisée des statuts utilisateurs (`active`, `inactive`, `banned`)

---

## 9. Postconditions

* Un token d’accès valide est stocké côté frontend
* Le refresh token est enregistré et traçable dans la base (`refresh_tokens`)
* Les droits d’accès sont vérifiés à chaque requête sécurisée
* Les utilisateurs inactifs ne peuvent pas accéder aux endpoints protégés

---

## 10. Dependencies

* Phase 1 : Configuration JWT (LexikJWT)
* Phase 2 : Groupes et rôles
* Phase 3 : Notifications Mercure
* Phase 5 : Gestion des abonnements Stripe (liaison avec `users → group → subscription`)

---

## 11. Notes techniques

* **Bundle utilisé :** `lexik/jwt-authentication-bundle`
* **Token refresh :** entité `refresh_tokens` liée à `users`
* **Hashage :** Argon2id (via Symfony PasswordHasher)
* **Sécurité :** CORS + HTTPS obligatoire + révoquation refresh automatique
* **Préparation Auth0 :** provider social configurable dans `.env` (phase ultérieure)
* **Logs :** journalisation des connexions dans `var/log/auth.log`

---

## 12. Future Extensions

* Intégration complète Auth0 (Instagram, Google, Facebook)
* Historique des connexions et appareils utilisés
* Activation via lien email (Brevo)
* Double authentification (2FA via code email ou app)
* Limitation des tentatives de connexion (brute-force protection)

---

Projet HALO – Cas d’utilisation : **Authentication & User Roles**
Version : 1.0.0
Mise à jour : Novembre 2025