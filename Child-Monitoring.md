# Use Case – Child Monitoring

## 1. Objective

Permettre au **parent** de créer, gérer et surveiller les comptes **enfants** au sein du groupe familial.  
Chaque enfant peut être associé à un ou plusieurs **comptes sociaux** (Instagram, TikTok, etc.), dont le contenu sera analysé automatiquement par HALO.

L’objectif est de détecter les comportements à risque, contenus sensibles ou interactions inappropriées, afin d’en informer le parent en temps réel.

---

## 2. Actors

| Acteur | Description |
|--------|--------------|
| **Parent** | Crée et supervise le compte de l’enfant |
| **Child** | Utilisateur surveillé, limité en droits |
| **Système HALO** | Effectue la collecte, l’analyse et les alertes |
| **OAuth Provider** | Fournisseur externe (Instagram, TikTok, etc.) |

---

## 3. Preconditions

- Le **parent** est connecté et dispose d’un groupe actif.  
- Le rôle du parent = `user_role = parent`.  
- L’enfant n’a pas encore de compte HALO ou est en attente d’invitation.  
- L’OAuth (mock ou réel) est opérationnel pour au moins une plateforme.  

---

## 4. Main Scenario (Nominal Flow)

| Étape | Action du parent | Réaction du système |
|-------|------------------|---------------------|
| 1 | Le parent ajoute un enfant depuis le tableau de bord | `POST /api/users` avec `role = child` et `group_id` |
| 2 | Le système crée un compte enfant lié au groupe familial | Enregistrement dans `users` (rôle = child) |
| 3 | Le parent invite l’enfant à connecter un compte social | HALO envoie un lien sécurisé d’OAuth |
| 4 | L’enfant autorise HALO à accéder à son compte Instagram (mock) | Token sauvegardé dans `accounts` |
| 5 | Le système synchronise les contenus récents | `AccountSyncService` → `ContentRepository` |
| 6 | Les contenus sont analysés automatiquement | `AIAnalysisService` → `Alert` si contenu sensible |
| 7 | Le parent reçoit une notification Mercure | `Notification(type=alert)` visible sur le dashboard |
| 8 | Le parent consulte les détails | `GET /api/contents/{id}` et `GET /api/alerts/{id}` |
| 9 | L’enfant reste visible dans la liste des comptes surveillés | `GET /api/users?role=child` |

---

## 5. Alternative Flows

| Cas | Description | Comportement |
|------|--------------|--------------|
| L’enfant refuse la connexion OAuth | OAuth interrompu | Message “Connexion annulée” + option relancer l’invitation |
| Token expiré | Jeton invalide | Tentative automatique de refresh |
| Aucun contenu trouvé | Pas de nouvelles publications | Message “Aucun contenu récent à analyser” |
| Enfant supprimé du groupe | Suppression du compte | Contenus et alertes archivés |
| Analyse IA en erreur | Timeout ou API down | Marquage `analysis_status = failed` + log |

---

## 6. Linked Entities

| Entité | Description |
|---------|--------------|
| `users` | Comptes enfants (rôle = child) |
| `groups` | Groupe familial parent/enfant |
| `accounts` | Comptes sociaux connectés de l’enfant |
| `contents` | Publications analysées |
| `alerts` | Alertes IA associées aux contenus |
| `notifications` | Messages envoyés au parent |

---

## 7. Linked Endpoints

```

POST   /api/users
GET    /api/users?role=child
POST   /api/accounts/connect
POST   /api/accounts/sync
GET    /api/contents
GET    /api/alerts

```

---

## 8. Expected Output

- Le parent voit chaque enfant listé avec :
  - le nom et la date de naissance,
  - les plateformes connectées,
  - le statut de synchronisation,
  - le nombre d’alertes actives.
- Les publications de l’enfant sont analysées automatiquement.
- Les alertes sont visibles en temps réel côté parent.
- Le parent peut désactiver un compte enfant à tout moment.

---

## 9. Postconditions

- Les enfants sont enregistrés dans `users` avec rôle `child`.  
- Les comptes sociaux liés apparaissent dans `accounts`.  
- Les publications analysées sont stockées dans `contents`.  
- Les alertes créées apparaissent sur le dashboard parent.  
- Le lien parent/enfant est visible dans le groupe (`group_id`).  

---

## 10. Dependencies

- Phase 2 – Authentification & Groupes  
- Phase 3 – Synchronisation de contenu (AccountSyncService)  
- Phase 6 – Notifications temps réel (Mercure)  
- Issue 10 – OAuth Mock (Instagram / TikTok)  
- Issue 11 – Content Synchronization  

---

## 11. Notes techniques

- **Backend :** Symfony 7 + Doctrine ORM  
- **Frontend :** React + MUI (table enfants, filtres, actions rapides)  
- **Authentification :** JWT + refresh tokens  
- **Notifications :** Mercure Hub  
- **Stockage :** S3 (future intégration pour médias)  
- **Analyse :** IA Mistral asynchrone (Phase 9)  

---

## 12. Future Extensions

- Ajout d’un **score comportemental global** par enfant  
- Graphique comparatif entre enfants d’un même groupe  
- Option “Mode confidentiel” (masquer certains contenus sensibles)  
- Synchronisation automatique planifiée (CRON / Messenger queue)  

---

Projet HALO – Cas d’utilisation : Child Monitoring  
Version : 1.0.0  
Mise à jour : Novembre 2025