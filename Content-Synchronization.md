# Use Case – Content Synchronization (Instagram Mock → Real API)

## 1. Objective

Mettre en place la **synchronisation des contenus** issus des comptes connectés (Instagram, TikTok, etc.) afin de les rendre disponibles pour l’analyse IA et la génération d’alertes.  
Cette phase démarre avec une **simulation (mock)** pour Instagram, avant l’intégration réelle de l’API Graph.

L’objectif est de garantir une récupération fiable, incrémentale et sécurisée des publications des utilisateurs liés, tout en respectant la logique de tokens OAuth et de détection de doublons.

---

## 2. Actors

| Acteur | Description |
|--------|--------------|
| **Utilisateur (Parent / Enfant)** | Propriétaire du compte social connecté |
| **Système HALO** | Gère la synchronisation, stocke les contenus et leurs métadonnées |
| **API Instagram (Mock / Réelle)** | Source externe des publications |
| **AI Engine (Mistral)** | Analyse ultérieure des contenus synchronisés |

---

## 3. Preconditions

- L’utilisateur a connecté un compte social via OAuth (`accounts` table).  
- Le token d’accès est valide ou rafraîchissable (`refresh_token` présent).  
- Le service `AccountSyncService` est configuré côté backend.  
- Les entités `accounts` et `contents` existent dans la base.  
- Le mock Instagram est disponible localement (`/mock/instagram/posts.json`).  

---

## 4. Main Scenario (Nominal Flow)

| Étape | Processus | Réaction du système |
|-------|------------|---------------------|
| 1 | L’utilisateur déclenche la synchronisation manuellement ou automatiquement | `POST /api/accounts/sync` |
| 2 | HALO vérifie la validité du token OAuth | `AccountSyncService->checkTokenExpiration()` |
| 3 | Si expiré, le token est rafraîchi via OAuth | `refresh_token` → nouveau `access_token` |
| 4 | HALO interroge l’API (mock ou réelle) | `InstagramAdapter->fetchPosts()` |
| 5 | Le système reçoit une liste de publications | JSON (id, caption, media_url, timestamp) |
| 6 | HALO enregistre les nouveaux contenus | `contents` + métadonnées complètes |
| 7 | Les doublons sont ignorés (via `external_id`) | Pas de duplication en base |
| 8 | Chaque contenu est marqué `analysis_status = pending` | Prêt pour la file IA |
| 9 | HALO journalise la synchronisation | `sync.log` + métriques globales |

---

## 5. Alternative Flows

| Cas | Description | Comportement |
|------|--------------|--------------|
| Token expiré | Refresh automatique avant synchronisation | Si échec → compte marqué “expired” |
| API non disponible | Timeout ou 500 | Retry différé + log d’erreur |
| Aucun nouveau contenu | Résultat vide | Rien à enregistrer, statut `up_to_date` |
| Format de données invalide | JSON malformé | Log d’erreur + skip du contenu |
| Doublon détecté | `external_id` déjà présent | Contenu ignoré (non réécrit) |

---

## 6. Linked Entities

| Entité | Description |
|---------|--------------|
| `accounts` | Compte social connecté (Instagram, TikTok...) |
| `contents` | Publications synchronisées |
| `refresh_tokens` | Permet la rotation OAuth et rafraîchissement automatique |
| `alerts` | Générées plus tard selon score IA |
| `reports` | Incluent les statistiques d’activité synchronisée |

---

## 7. Linked Endpoints

```

GET    /api/accounts
POST   /api/accounts/sync
GET    /api/contents
GET    /api/contents/{id}

````

---

## 8. Expected Output

- Contenus importés dans `contents` :
  - ID externe, texte, URL média, date de publication
  - Score initial vide (en attente d’analyse)
  - Relation vers `account_id`
- Journalisation complète de la synchronisation :
  - Nombre de nouveaux contenus
  - Nombre ignorés (doublons)
  - Statut du token et durée de traitement
- API REST fonctionnelle pour :
  - Lister les comptes et leurs statuts
  - Déclencher ou planifier la synchronisation

---

## 9. Postconditions

- Les nouveaux contenus sont enregistrés dans `contents`.  
- Les doublons sont détectés et exclus.  
- Les tokens expirés sont renouvelés ou invalidés proprement.  
- Le système est prêt à transmettre ces contenus à Mistral pour analyse.  
- Les logs contiennent les détails de la session de synchronisation.  

---

## 10. Dependencies

- **Issue 8** – OAuth (Auth0 / Instagram) opérationnel  
- **Issue 10** – AccountSyncService implémenté  
- **Phase 3** – AI Analysis (Mistral) prête à recevoir les contenus  
- **Phase 9** – Notification/Alert system configuré  

---

## 11. Notes techniques
- **Service principal :** `AccountSyncService`
- **Adaptateurs :**  
  - `InstagramAdapter` (mock → API réelle)  
  - `TikTokAdapter` (prévu ultérieurement)
- **Format mock (JSON local)** :
```json
  [
    {
      "id": "IG12345",
      "caption": "Positive vibes only",
      "media_url": "https://cdn.halo.mock/ig1.jpg",
      "timestamp": "2025-11-10T15:00:00Z",
      "like_count": 42,
      "comments_count": 5
    }
  ]
```
* **API Réelle :**
  * Endpoint : `https://graph.instagram.com/me/media`
  * Scopes : `user_profile,user_media`
  * Token refresh : `https://graph.instagram.com/refresh_access_token`
* **Fréquence :**
  * Sync manuelle (API call)
  * Sync automatique via CRON ou worker (1/jour)
* **Journalisation :**
  * `var/log/sync.log`
  * Exemple :
```
    [2025-11-12 09:32] Sync Instagram account #15 → 4 new contents
    [2025-11-12 09:32] Token refreshed successfully
    [2025-11-12 09:33] 0 duplicates skipped
```

---

## 12. Example Output
```json
{
  "synced": 4,
  "duplicates": 0,
  "errors": 0,
  "token_refreshed": true,
  "last_sync_at": "2025-11-12T09:33:00Z"
}
```

---

## 13. Future Extensions
* Support de **synchronisation multi-plateforme** (TikTok, YouTube)
* Passage complet au mode **asynchrone via workers**
* Ajout de **statistiques de synchronisation** dans les rapports hebdos
* Intégration de **webhooks** pour synchronisation en temps réel
* Optimisation de la bande passante (diff sync / delta only)

---

**Projet HALO – Cas d'utilisation : Content Synchronization (Instagram Mock → Real API)**  
Version : 1.0.0  
Mise à jour : Novembre 2025