# Use Case – Parent Dashboard

## 1. Objective

Permettre au **parent** de consulter et gérer en temps réel les activités, alertes et rapports du groupe familial.  
Le tableau de bord centralise :
- les **contenus analysés** provenant des comptes sociaux liés,
- les **alertes détectées** par le moteur IA,
- et les **rapports PDF** générés automatiquement.

L’objectif principal est de fournir une **vue claire et actionnable** sur le comportement numérique des enfants.

---

## 2. Actors

| Acteur | Description |
|--------|--------------|
| **Parent** | Utilisateur principal du groupe familial |
| **Système HALO** | Gère la synchronisation, l’analyse IA et les alertes |
| **Child** | Source de contenu analysé |
| **NotificationService / Mercure** | Diffuse les alertes en temps réel |

---

## 3. Preconditions

- Le parent dispose d’un **compte actif** (rôle = parent)
- Le groupe familial est **créé et actif**
- Au moins un **compte social connecté** (via OAuth / mock)
- Le moteur d’analyse et la synchronisation sont opérationnels
- Le parent est **authentifié via JWT** et connecté au dashboard React

---

## 4. Main Scenario (Nominal Flow)

| Étape | Action du parent | Réaction du système |
|-------|------------------|---------------------|
| 1 | Se connecte au tableau de bord HALO | Chargement des données utilisateur via `/api/me` |
| 2 | Accède à la page “Alertes & Activités” | Le frontend appelle `/api/alerts` et `/api/contents` |
| 3 | Les données sont affichées | Liste paginée avec score et gravité |
| 4 | Le parent clique sur “Synchroniser les comptes” | Envoi d’un `POST /api/accounts/sync` |
| 5 | Le backend récupère les publications récentes | Service `AccountSyncService` → `ContentRepository` |
| 6 | L’analyse IA est lancée en arrière-plan | Statuts “pending” → “analyzed” |
| 7 | Si un risque est détecté | Création d’une entrée `Alert` et `Notification` |
| 8 | Le parent voit l’alerte en temps réel | Diffusion via **Mercure (topic: alerts)** |
| 9 | Le parent consulte le rapport hebdomadaire | Téléchargement via `/api/reports/{id}/download` |
| 10 | Le parent marque les alertes comme résolues | Patch sur `/api/alerts/{id}` (`resolved = true`) |

---

## 5. Alternative Flows

| Cas | Description | Comportement |
|------|--------------|--------------|
| Aucun compte connecté | L’utilisateur n’a pas encore lié de plateforme | Message “Aucun compte social connecté” + lien vers `/settings/accounts` |
| Token expiré | L’OAuth d’un compte n’est plus valide | Système tente un refresh, sinon envoie une notification |
| Aucune alerte détectée | Aucune anomalie IA | Tableau vide avec message informatif |
| Rapport non disponible | Aucun PDF généré pour la période | Message “Le rapport hebdomadaire n’est pas encore prêt” |
| Déconnexion inattendue | Token expiré côté frontend | Redirection automatique vers la page de connexion |

---

## 6. Linked Entities

| Entité | Description |
|---------|--------------|
| `users` | Représente le parent connecté |
| `groups` | Groupe familial du parent |
| `accounts` | Comptes sociaux connectés (Instagram, TikTok, etc.) |
| `contents` | Publications récupérées |
| `alerts` | Alertes IA générées |
| `notifications` | Avertissements temps réel |
| `reports` | Rapports PDF associés au groupe |

---

## 7. Linked Endpoints

```

GET    /api/me
GET    /api/alerts
GET    /api/contents
POST   /api/accounts/sync
GET    /api/reports
GET    /api/reports/{id}/download
PATCH  /api/alerts/{id}

```

---

## 8. Expected Output

- Tableau de bord à jour affichant :
  - le **nombre d’alertes** actives,
  - les **tendances par gravité**,
  - les **contenus récents analysés**,
  - le lien vers le dernier **rapport PDF**.
- Notifications reçues via Mercure à chaque nouvelle alerte.
- Synchronisation réussie et données cohérentes avec la base.

---

## 9. Postconditions

- Les nouveaux contenus sont enregistrés dans `contents`
- Les alertes IA correspondantes sont ajoutées dans `alerts`
- Les notifications sont diffusées via Mercure
- Le parent peut télécharger ou consulter le rapport
- Les alertes résolues passent à `resolved = true`

---

## 10. Dependencies

- Phase 2 : Authentification & Groupes
- Phase 3 : Synchronisation de contenu (AccountSyncService)
- Phase 4 : Rapports PDF
- Phase 6 : Notifications Mercure
- Issue 10 : Synchronisation Instagram Mock
- Issue 25 : Dashboard React

---

## 11. Notes techniques

- **Frontend :** React + MUI  
- **Backend :** Symfony (API REST, Doctrine ORM)  
- **Notifications :** Mercure Hub  
- **Analyse :** Moteur Mistral (IA hybride, phase 9)  
- **Stockage :** Local → S3 (rapports et médias)  
- **Sécurité :** JWT + refresh tokens

---

## 12. Future Extensions

- Ajout d’un **filtres par gravité et période** dans le dashboard  
- Graphique d’évolution des alertes par semaine  
- Export CSV / PDF des activités  
- Module IA explicatif (affichage des labels Mistral)

---

Projet HALO – Cas d’utilisation : Parent Dashboard  
Version : 1.0.0  
Mise à jour : Novembre 2025
