<html><body>
<!--StartFragment--><html><head></head><body><h1>Modèle Logique de Données (MLD) – HALO Project</h1>
<p>Ce document décrit le <strong>Modèle Logique de Données (MLD)</strong> du projet HALO.<br>
Il définit la structure complète de la base de données, les entités principales, leurs relations, et les types d'énumérations utilisés.</p>
<hr>
<h2>1. Présentation générale</h2>
<p>Le modèle de données HALO a été conçu selon trois principes :</p>
<ol>
<li><strong>Simplicité</strong> – cohérent avec le CDC (Cahier des Charges).</li>
<li><strong>Évolutivité</strong> – compatible avec les futures phases (IA, S3, notifications temps réel).</li>
<li><strong>Séparation logique</strong> – entre utilisateurs, abonnements, et analyses.</li>
</ol>
<p>Les données sont organisées en <strong>six domaines fonctionnels</strong> :</p>

Domaine | Description
-- | --
Core | Utilisateurs, groupes, comptes sociaux
Contenu | Publications, analyses et alertes
Abonnement | Plans, abonnements et paiements
Sécurité | Tokens et audit des sessions
Communication | Notifications et rapports
Stockage | Gestion des fichiers et intégration S3


<hr>
<h2>9. Sécurité et conformité</h2>
<ul>
<li>Toutes les relations sensibles utilisent des clés étrangères avec <code>ON DELETE CASCADE</code>.</li>
<li>Les mots de passe sont hashés avec <strong>Argon2id</strong>.</li>
<li>Aucune donnée confidentielle n'est exposée directement via les API.</li>
<li>Le RGPD est respecté (possibilité d'anonymiser les utilisateurs supprimés).</li>
</ul>
<hr>
<h2>10. Extensions futures</h2>
<ul>
<li>Table <code>analysis_results</code> (optionnelle, phase IA)</li>
<li>Table <code>audit_logs</code> (traçabilité admin)</li>
<li>Ajout de <code>files</code> pour S3 (si stockage multi-type)</li>
<li>Indexation Elasticsearch (pour les recherches complexes)</li>
</ul>
<hr>
<p><strong>Projet HALO – Modèle Logique de Données (v1.0.0)</strong></p></body></html><!--EndFragment-->
</body>
</html># Modèle Logique de Données (MLD) – HALO Project

Ce document décrit le **Modèle Logique de Données (MLD)** du projet HALO.  
Il définit la structure complète de la base de données, les entités principales, leurs relations, et les types d'énumérations utilisés.

---

## 1. Présentation générale

Le modèle de données HALO a été conçu selon trois principes :

1. **Simplicité** – cohérent avec le CDC (Cahier des Charges).
2. **Évolutivité** – compatible avec les futures phases (IA, S3, notifications temps réel).
3. **Séparation logique** – entre utilisateurs, abonnements, et analyses.

Les données sont organisées en **six domaines fonctionnels** :

| Domaine | Description |
|----------|--------------|
| Core | Utilisateurs, groupes, comptes sociaux |
| Contenu | Publications, analyses et alertes |
| Abonnement | Plans, abonnements et paiements |
| Sécurité | Tokens et audit des sessions |
| Communication | Notifications et rapports |
| Stockage | Gestion des fichiers et intégration S3 |

---

## 2. Visualisation du schéma

Lien vers le diagramme complet sur **dbdiagram.io** :  
[[Voir le schéma HALO sur dbdiagram.io](https://dbdiagram.io/d/6819ece35b2fc4582f69e91b)](https://dbdiagram.io/d/6819ece35b2fc4582f69e91b)

---

## 3. Énumérations globales

```sql
Enum user_role {
  parent
  child
  admin
}

Enum alert_frequency {
  daily
  weekly
}

Enum analysis_status {
  pending
  analyzed
  flagged
}

Enum severity_level {
  low
  medium
  high
}

Enum platform_type {
  instagram
  tiktok
  facebook
  twitter
  youtube
}

Enum plan_name {
  Free
  Trial
  Pro
}

Enum subscription_status {
  active
  trialing
  canceled
  expired
}
```

---

## 4. Tables principales

### Table `users`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant unique |
| group_id | int (FK) | Référence au groupe |
| role | enum(user_role) | parent, child, admin |
| firstname | varchar(100) | Prénom |
| lastname | varchar(100) | Nom |
| email | varchar(150) | Unique |
| password | varchar(255) | Hashé (Argon2id) |
| date_of_birth | date | Date de naissance |
| alert_frequency | enum(alert_frequency) | daily / weekly |
| email_verified_at | datetime | Validation e-mail |
| account_status | varchar(20) | actif, suspendu, etc. |
| trial_end_at | datetime | Fin de période d'essai |
| created_at | datetime | Création |
| updated_at | datetime | Mise à jour |

### Table `groups`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| owner_id | int (FK) | Référence au parent propriétaire |
| name | varchar(100) | Nom du groupe |
| type | varchar(50) | family, organization |
| created_at | datetime | Création |
| updated_at | datetime | Mise à jour |

**Relations :**
- 1 group → N users
- 1 group → 1 subscription
- 1 group → N reports

### Table `accounts`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| user_id | int (FK) | Référence utilisateur |
| platform | enum(platform_type) | Plateforme sociale |
| external_user_id | varchar(100) | ID externe (Instagram, etc.) |
| username | varchar(100) | Nom d'utilisateur |
| scopes | text | Permissions OAuth |
| token | text | Access token |
| refresh_token | text | Refresh token |
| expires_at | datetime | Expiration token |
| connected_at | datetime | Date de connexion initiale |
| last_sync_at | datetime | Dernière synchronisation |
| status | varchar(20) | actif, expiré |
| created_at | datetime | Création |
| updated_at | datetime | Mise à jour |

### Table `contents`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| account_id | int (FK) | Référence au compte social |
| body | text | Texte du post |
| url | text | URL du contenu |
| media_type | varchar(50) | image, video, etc. |
| language | varchar(10) | Langue détectée |
| posted_by | varchar(100) | Auteur |
| posted_at | datetime | Date du post |
| score | decimal(5,2) | Score de risque |
| labels | json | Catégories détectées |
| analysis_status | enum(analysis_status) | pending / analyzed / flagged |
| created_at | datetime | Création |
| updated_at | datetime | Mise à jour |

**Relations :**
- 1 account → N contents
- 1 content → N alerts

### Table `alerts`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| content_id | int (FK) | Référence au contenu |
| severity | enum(severity_level) | low / medium / high |
| message | text | Description du problème |
| detected_at | datetime | Date de détection |
| notified_at | datetime | Date de notification |
| resolved | boolean | Statut de résolution |

### Table `reports`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| group_id | int (FK) | Groupe associé |
| path | text | Chemin du fichier PDF |
| period_start | datetime | Début de la période |
| period_end | datetime | Fin de la période |
| sent_at | datetime | Envoi du rapport |
| created_at | datetime | Date de création |

---

## 5. Abonnements & Paiements

### Table `plans`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| name | enum(plan_name) | Free / Trial / Pro |
| description | text | Description du plan |
| price | decimal(10,2) | Prix |
| duration_days | int | Durée |
| features | json | Fonctionnalités |
| is_active | boolean | Actif ou non |
| created_at | datetime | Création |
| updated_at | datetime | Mise à jour |

### Table `subscriptions`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| group_id | int (FK) | Groupe concerné |
| plan_id | int (FK) | Plan souscrit |
| status | enum(subscription_status) | active / trialing / canceled / expired |
| start_at | datetime | Début |
| end_at | datetime | Fin |
| stripe_session_id | varchar(100) | ID de session Stripe |
| stripe_subscription_id | varchar(100) | ID d'abonnement Stripe |
| canceled_at | datetime | Annulation |
| created_at | datetime | Création |
| updated_at | datetime | Mise à jour |

### Table `payments`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| subscription_id | int (FK) | Référence à l'abonnement |
| stripe_payment_id | varchar(100) | ID du paiement Stripe |
| amount | decimal(10,2) | Montant payé |
| currency | varchar(10) | Devise |
| status | varchar(20) | paid, pending, failed |
| invoice_pdf | text | URL ou chemin facture |
| paid_at | datetime | Date du paiement |
| created_at | datetime | Date de création |

---

## 6. Sécurité & Sessions

### Table `refresh_tokens`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| user_id | int (FK) | Référence utilisateur |
| token | text | Token JWT |
| revoked | boolean | Révoqué ou non |
| revoked_at | datetime | Date de révocation |
| created_at | datetime | Création |
| expires_at | datetime | Expiration |

---

## 7. Notifications

### Table `notifications`

| Champ | Type | Description |
|-------|------|-------------|
| id | int (PK) | Identifiant |
| user_id | int (FK) | Référence utilisateur |
| title | varchar(100) | Titre |
| message | text | Corps du message |
| type | varchar(50) | alert, report, system |
| read | boolean | Lu / Non lu |
| read_at | datetime | Lecture |
| created_at | datetime | Création |

---

## 8. Relations globales

| Relation | Type |
|----------|------|
| groups 1–N users | |
| users 1–N accounts | |
| accounts 1–N contents | |
| contents 1–N alerts | |
| groups 1–N reports | |
| groups 1–1 subscriptions | |
| plans 1–N subscriptions | |
| users 1–N notifications | |
| users 1–N refresh_tokens | |
| subscriptions 1–N payments | |

---

## 9. Sécurité et conformité

- Toutes les relations sensibles utilisent des clés étrangères avec `ON DELETE CASCADE`.
- Les mots de passe sont hashés avec **Argon2id**.
- Aucune donnée confidentielle n'est exposée directement via les API.
- Le RGPD est respecté (possibilité d'anonymiser les utilisateurs supprimés).

---

## 10. Extensions futures

- Table `analysis_results` (optionnelle, phase IA)
- Table `audit_logs` (traçabilité admin)
- Ajout de `files` pour S3 (si stockage multi-type)
- Indexation Elasticsearch (pour les recherches complexes)

---

**Projet HALO – Modèle Logique de Données (v1.0.0)**