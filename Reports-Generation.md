# Use Case – Reports Generation

## 1. Objective

Permettre à HALO de **générer automatiquement des rapports hebdomadaires** pour chaque groupe familial, résumant l’activité des enfants : alertes, contenus analysés, et statistiques de gravité.  
Ces rapports sont d’abord générés **en local** sous forme de PDF, puis, dans une phase ultérieure, **stockés sur S3** et **envoyés par email** via Brevo.

L’objectif est de fournir au parent une **vision synthétique et lisible** des comportements en ligne surveillés, tout en assurant la traçabilité des données et l’automatisation du processus.

---

## 2. Actors

| Acteur | Description |
|--------|--------------|
| **Parent** | Reçoit le rapport hebdomadaire par email |
| **Système HALO** | Génère et stocke le rapport PDF |
| **Brevo** | Service d’envoi d’emails (intégré en phase 8) |
| **S3 Storage** | Service de stockage externe (intégré en phase ultérieure) |

---

## 3. Preconditions

- Le **groupe** est actif et contient au moins un parent et un enfant.  
- Des contenus et alertes existent pour la période donnée.  
- Le service `ReportService` est configuré.  
- Le répertoire `/storage/reports/` existe (local).  
- L’utilisateur parent est **authentifié** et autorisé à consulter le rapport.  
- (Optionnel) La configuration S3 et Brevo est prête pour les phases suivantes.  

---

## 4. Main Scenario (Nominal Flow)

| Étape | Action / Processus | Réaction du système |
|-------|---------------------|---------------------|
| 1 | Le CRON ou un parent déclenche la génération | `POST /api/reports/generate` |
| 2 | Le backend collecte les données du groupe | `ReportDataCollector` → stats d’alertes et contenus |
| 3 | Les données sont injectées dans un template Twig | `report.html.twig` |
| 4 | Le PDF est généré localement | `dompdf` ou `snappy` |
| 5 | Le fichier est enregistré dans `/storage/reports/` | Chemin sauvegardé en base (`reports.path`) |
| 6 | Le rapport devient disponible via l’API | `GET /api/reports/{id}` et `download` |
| 7 | (Optionnel - Phase 8) Le rapport est envoyé via Brevo | Email avec pièce jointe PDF |
| 8 | (Optionnel - Phase ultérieure) Le fichier est transféré sur S3 | Lien S3 sauvegardé en base |

---

## 5. Alternative Flows

| Cas | Description | Comportement |
|------|--------------|--------------|
| Pas de données | Aucun contenu ou alerte sur la période | Génération d’un rapport “vide” avec message informatif |
| Erreur PDF | Problème de génération | Statut `FAILED` + log dans `var/log/reports.log` |
| Envoi Brevo échoué | API ou clé non disponible | Retente + fallback Mercure notification |
| Stockage S3 indisponible | Erreur réseau ou credentials | Stockage local conservé + flag `sync_pending` |

---

## 6. Linked Entities

| Entité | Description |
|---------|--------------|
| `groups` | Groupe familial concerné |
| `reports` | Métadonnées du rapport généré |
| `alerts` | Données agrégées pour le rapport |
| `contents` | Contenus analysés sur la période |
| `notifications` | Notifications envoyées lors de la génération |
| `users` | Parent destinataire du rapport |

---

## 7. Linked Endpoints

```

POST   /api/reports/generate
GET    /api/reports
GET    /api/reports/{id}
GET    /api/reports/{id}/download
POST   /api/reports/{id}/resend
DELETE /api/reports/{id}

```

---

## 8. Expected Output

- Rapport PDF généré avec :
  - Le nom du groupe et la période concernée
  - Le nombre total d’alertes et leur gravité
  - Les statistiques par catégorie (violence, insultes, harcèlement)
  - Les tendances sur 7 jours
  - Les comptes connectés et leur activité
- Le PDF est :
  - sauvegardé localement (`/storage/reports/`)
  - téléchargeable depuis l’API
  - prêt à être envoyé par email
- En phase ultérieure :
  - Upload automatique sur **S3**
  - Stockage du lien public/privé dans la base
  - Nettoyage local après succès (optionnel)

---

## 9. Postconditions

- Le rapport est enregistré dans la table `reports`
- Le fichier PDF est disponible localement
- Les statistiques sont cohérentes avec la période donnée
- Les parents peuvent télécharger ou recevoir le rapport par email
- En cas d’échec, le rapport est marqué `FAILED` et loggé

---

## 10. Dependencies

- Phase 3 – Alertes et contenus disponibles  
- Phase 6 – Notifications (pour envoi ou alerte d’échec)  
- Phase 8 – Brevo Integration (emailing réel)  
- Future – Stockage S3 (Issue 40 – HALO S3 Storage Integration)  

---

## 11. Notes techniques

- **Service principal :** `App\Service\ReportService`  
- **Génération PDF :** `dompdf/dompdf`  
- **Template :** `/templates/reports/report.html.twig`  
- **Stockage local :** `/storage/reports/`  
- **Stockage futur :** Amazon S3 ou MinIO (`flysystem`)  
- **Notification :** `NotificationService` (succès / échec)  
- **Log :** `var/log/reports.log`  
- **Sécurité :** accès restreint au parent du groupe concerné  

---

## 12. Future Extensions

- Génération automatique via CRON chaque dimanche  
- Export CSV ou JSON complémentaire  
- Tableau des rapports dans le dashboard React  
- Passage complet à **S3 Storage** (cloud) avec nettoyage local  
- Signature électronique (intégrité du PDF)  
- Historique des rapports envoyés (via `notifications`)

---

Projet HALO – Cas d’utilisation : Reports Generation  
Version : 1.0.0  
Mise à jour : Novembre 2025