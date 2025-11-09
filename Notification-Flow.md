# Use Case – Notifications & Alerts

## 1. Objective

Permettre au système HALO de **détecter automatiquement les alertes** issues de l’analyse des contenus (IA Mistral)  
et de **notifier les parents en temps réel** via le **Mercure Hub**, afin d’assurer une réaction rapide face à un risque potentiel.

L’objectif est de fournir un **système d’alerte unifié**, fiable et non intrusif, relié à la fois au backend, à la base de données et au dashboard React.

---

## 2. Actors

| Acteur | Description |
|--------|--------------|
| **Parent** | Reçoit les alertes et notifications temps réel |
| **Child** | Génère le contenu analysé et surveillé |
| **Système HALO** | Détecte, enregistre et publie les alertes |
| **Mercure Hub** | Diffuse les notifications push instantanées |
| **NotificationService** | Gère l’envoi, la persistence et le marquage des notifications |

---

## 3. Preconditions

- Le parent et l’enfant appartiennent au même groupe (`group_id`).  
- Les contenus analysés existent dans la table `contents`.  
- Le service IA (Mistral) ou le mock est fonctionnel.  
- Le **Mercure Hub** est configuré et en ligne.  
- Le **frontend** est abonné via JWT au topic du groupe.  
- Le `NotificationService` est opérationnel côté backend.  

---

## 4. Main Scenario (Nominal Flow)

| Étape | Processus | Réaction du système |
|-------|------------|---------------------|
| 1 | L’IA analyse un nouveau contenu (`ContentAnalysisJob`) | Score et labels calculés |
| 2 | Un contenu est jugé sensible (`score > seuil`) | Création d’une alerte (`AlertRepository->create()`) |
| 3 | HALO enregistre l’alerte dans la table `alerts` | Champs : `severity`, `message`, `detected_at` |
| 4 | Le système crée une notification liée | `NotificationService->createForParent()` |
| 5 | HALO publie la notification sur Mercure | `mercure.publish('/groups/{id}/alerts', data)` |
| 6 | Le frontend React reçoit l’événement | L’alerte apparaît instantanément sur le dashboard |
| 7 | Le parent ouvre ou marque la notification comme lue | `PATCH /api/notifications/{id}` (`read = true`) |

---

## 5. Alternative Flows

| Cas | Description | Comportement |
|------|--------------|--------------|
| Aucun parent connecté | Notification toujours stockée | Sera affichée à la prochaine connexion |
| Mercure inactif | Pas de push temps réel | Notification stockée + fallback via email Brevo |
| IA en erreur | Pas d’alerte générée | Log technique + notification système interne |
| Notification déjà existante | Doublon détecté | Ignorée via clé `content_id + type` |
| Parent désactive les alertes | Paramètre `alert_frequency` = `weekly` | Notifications regroupées dans le rapport PDF |

---

## 6. Linked Entities

| Entité | Description |
|---------|--------------|
| `alerts` | Contient les alertes générées par l’analyse |
| `contents` | Source analysée par le moteur IA |
| `notifications` | Messages destinés aux utilisateurs |
| `users` | Récepteurs des notifications (rôle parent) |
| `groups` | Contexte d’appartenance parent/enfant |

---

## 7. Linked Endpoints

```

GET    /api/alerts
GET    /api/alerts/{id}
POST   /api/alerts/acknowledge
GET    /api/notifications
PATCH  /api/notifications/{id}
DELETE /api/notifications/{id}

````

---

## 8. Expected Output

- Lorsqu’un contenu sensible est détecté :
  - Une alerte est créée et stockée (`alerts` table)
  - Une notification correspondante est générée (`notifications` table)
  - Le parent reçoit un message **instantané** via Mercure :
    ```
    🚨 Alerte : Contenu sensible détecté sur le compte d’Emma
    ```
  - Le tableau de bord affiche :
    - Type d’alerte
    - Niveau de gravité
    - Date et source du contenu
    - Lien direct vers le post concerné  

---

## 9. Postconditions

- L’alerte est enregistrée dans la base (`alerts`).  
- La notification est marquée comme envoyée (`read = false`).  
- Le parent peut la consulter, la supprimer ou la marquer comme lue.  
- Le dashboard React est mis à jour automatiquement via Mercure.  

---

## 10. Dependencies

- Phase 3 – Synchronisation de contenu (AccountSyncService)  
- Phase 6 – Notifications et Mercure Hub configurés  
- Phase 9 – IA Mistral (analyse réelle ou mock)  
- Issue 13 – NotificationService opérationnel  
- Issue 22 – Analyse IA et Alert Detection  

---

## 11. Notes techniques

- **Backend :** Symfony 7 + Mercure Bundle  
- **Frontend :** React + EventSource (abonnement Mercure)  
- **Service clé :** `NotificationService`, `AlertService`  
- **Hub Mercure :** `/hub/.well-known/mercure`  
- **Topics :** `/groups/{id}/alerts`, `/users/{id}/notifications`  
- **Format push :** JSON `{ type, title, message, payload }`  
- **Fallback :** Brevo email si push impossible  
- **Sécurité :** JWT signé (scope Mercure topics)  

---

## 12. Future Extensions

- Ajout de **catégories d’alerte** (harcèlement, toxicité, image explicite)  
- Historique complet des alertes dans le tableau de bord  
- Notification sonore / push mobile (PWA)  
- Archivage automatique des alertes après 30 jours  
- Intégration d’un système de **score comportemental global**  

---

Projet HALO – Cas d’utilisation : Notifications & Alerts  
Version : 1.0.0  
Mise à jour : Novembre 2025