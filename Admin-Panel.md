# Use Case – Admin Panel (Interface et Fonctionnalités Administrateur)

## 1. Objective

Mettre en place une **interface d’administration** permettant de superviser le bon fonctionnement de la plateforme HALO,  
de gérer les utilisateurs, les groupes, les abonnements et les rapports, ainsi que de consulter les journaux techniques.

L’objectif est de fournir aux administrateurs un espace sécurisé, centralisé et ergonomique pour :

- suivre l’activité globale du système,
- assister les parents en cas de problème,
- et gérer les plans d’abonnement ou données sensibles (RGPD).

---

## 2. Actors

| Acteur | Description |
|---------|-------------|
| **Administrateur HALO** | Utilisateur interne (rôle `admin`) ayant accès complet à la plateforme |
| **Système HALO** | Fournit les APIs et l’interface d’administration |
| **Parents / Groupes** | Données visibles ou gérables via l’interface admin |
| **Base de données HALO** | Source des informations (users, alerts, subscriptions, logs) |

---

## 3. Preconditions

- L’utilisateur est authentifié avec le rôle `admin`.
- Les tables `users`, `groups`, `plans`, `subscriptions`, `reports`, `alerts` existent et sont liées.
- Le backend expose des endpoints REST sécurisés (`ROLE_ADMIN`).
- Le frontend React est configuré avec une route dédiée `/admin`.

---

## 4. Main Scenario (Nominal Flow)

| Étape | Action | Résultat attendu |
|--------|---------|------------------|
| 1 | L’administrateur se connecte via Auth0 (compte admin) | Redirection vers `/admin/dashboard` |
| 2 | HALO affiche la synthèse du système | Nombre de groupes, utilisateurs, abonnements actifs |
| 3 | L’administrateur consulte la liste des utilisateurs | Filtrage par rôle, statut, date d’inscription |
| 4 | L’administrateur visualise un groupe familial | Membres, abonnements, rapports, alertes |
| 5 | L’administrateur modifie ou supprime un compte | Mise à jour en base + audit log |
| 6 | L’administrateur gère les plans et abonnements | Activation / désactivation d’un plan |
| 7 | L’administrateur consulte les logs système | Synchronisation, IA, paiements, erreurs |
| 8 | L’administrateur exporte un rapport global | CSV ou PDF récapitulatif (optionnel) |

---

## 5. Functional Scope

### Tableau de bord général
- Nombre total de **comptes parents / enfants**
- Nombre de **groupes actifs**
- Nombre d’**alertes générées**
- Statut des **workers IA / synchronisation**
- Dernier **rapport hebdomadaire global**

### Gestion des utilisateurs
- Liste paginée (`GET /api/admin/users`)
- Filtres : rôle, statut, groupe
- Actions :
  - Suspendre / réactiver un compte
  - Modifier le rôle (`parent` ↔ `child`)
  - Supprimer un utilisateur (soft delete)
- Accès direct aux logs et alertes du compte

### Gestion des groupes
- Liste paginée (`GET /api/admin/groups`)
- Détails d’un groupe :
  - Membres, plan actif, date de création
  - Dernier rapport et abonnement
- Actions :
  - Supprimer un groupe (avec confirmation)
  - Forcer le plan `Free`

### Gestion des abonnements
- Liste (`GET /api/admin/subscriptions`)
- Filtres : `active`, `trialing`, `expired`
- Actions :
  - Résilier un abonnement
  - Prolonger un essai
  - Forcer une synchronisation Stripe

### Gestion des rapports
- Liste (`GET /api/admin/reports`)
- Téléchargement direct PDF (`/download`)
- Suppression de rapports obsolètes
- Statistiques sur la génération hebdomadaire

### Logs et monitoring
- Visualisation des journaux :
  - `mistral.log` (IA)
  - `sync.log` (synchronisation)
  - `subscriptions.log` (paiements)
- Filtres : date, type, niveau (`INFO`, `ERROR`)
- Export CSV des logs

---

## 6. Linked Endpoints

<p>GET    /api/admin/dashboard<br>
GET    /api/admin/users<br>
PATCH  /api/admin/users/{id}<br>
DELETE /api/admin/users/{id}<br>
GET    /api/admin/groups<br>
GET    /api/admin/groups/{id}<br>
GET    /api/admin/subscriptions<br>
PATCH  /api/admin/subscriptions/{id}/cancel<br>
GET    /api/admin/reports<br>
GET    /api/admin/reports/{id}/download<br>
GET    /api/admin/logs</p>

---

## 7. UI Layout (Frontend React)

### Structure
- `/admin/dashboard` → Vue synthétique (cartes + stats)
- `/admin/users` → Table utilisateurs
- `/admin/groups` → Table groupes
- `/admin/subscriptions` → Table abonnements
- `/admin/reports` → Table rapports
- `/admin/logs` → Visualisation logs techniques

### Technologies
- React + Vite + MUI DataGrid
- Recharts (graphiques d’activité)
- Role-based routing :
  ```tsx
  &lt;Route path="/admin/*" element={&lt;RequireRole role="admin" /&gt;}&gt;
    ...
  &lt;/Route&gt;
</code></pre>
<hr>
<h2>8. Permissions &amp; Security</h2>
<ul>
<li>
<p>Middleware : <code>ROLE_ADMIN</code> requis pour tous les endpoints <code>/api/admin/*</code></p>
</li>
<li>
<p>Auth via <strong>session cookie</strong></p>
</li>
<li>
<p>Limitation des actions destructives :</p>
<ul>
<li>
<p>Confirmation modale pour suppression</p>
</li>
<li>
<p>Audit log automatique :</p>
<ul>
<li>
<p>utilisateur admin</p>
</li>
<li>
<p>date et heure</p>
</li>
<li>
<p>action effectuée</p>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<h2>9. Example Screens (to design in Figma)</h2>

Écran | Contenu clé
-- | --
Dashboard global | Cartes : utilisateurs, groupes, alertes, IA, abonnements
Utilisateurs | Tableau + filtres + actions
Groupes | Liste + détails + suppression
Abonnements | Statut, plan, date d’expiration
Rapports | Lien téléchargement PDF
Logs | Liste chronologique + filtrage


<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Auth &amp; rôles (<code>ROLE_ADMIN</code>) opérationnels</p>
</li>
<li>
<p>Endpoints CRUD pour <code>users</code>, <code>groups</code>, <code>subscriptions</code>, <code>reports</code></p>
</li>
<li>
<p>Services existants : <code>NotificationService</code>, <code>SubscriptionService</code>, <code>ReportService</code></p>
</li>
<li>
<p>MLD stable avec relations <code>users.group_id</code> et <code>subscriptions.plan_id</code></p>
</li>
</ul>
<hr>
<h2>11. Future Extensions</h2>
<ul>
<li>
<p>Ajout d’une section “Paramètres Système” (config, workers, clés API)</p>
</li>
<li>
<p>Export complet des données RGPD</p>
</li>
<li>
<p>Monitoring des performances IA (temps d’analyse moyen)</p>
</li>
<li>
<p>Tableau de bord temps réel via Mercure (statistiques en direct)</p>
</li>
<li>
<p>Interface mobile admin (simplifiée)</p>
</li>
</ul>
<hr>
<h2>12. Definition of Done</h2>
<ul>
<li>
<p>L’administrateur peut :</p>
<ul>
<li>
<p>se connecter et accéder à <code>/admin/dashboard</code>,</p>
</li>
<li>
<p>consulter les utilisateurs, groupes, abonnements et rapports,</p>
</li>
<li>
<p>modifier les rôles et statuts,</p>
</li>
<li>
<p>visualiser les logs du système,</p>
</li>
<li>
<p>effectuer des actions administratives sécurisées.</p>
</li>
</ul>
</li>
<li>
<p>Tous les endpoints <code>/api/admin/*</code> sont protégés par <code>ROLE_ADMIN</code>.</p>
</li>
<li>
<p>L’interface est claire, responsive et alignée avec la charte HALO.</p>
</li>
</ul>
<hr>
<p>Projet HALO – Cas d’utilisation : <strong>Admin Panel</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>