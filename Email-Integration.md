# Use Case – Email Integration (Brevo)

## 1. Objective

Assurer l’**envoi automatisé et fiable des e-mails** (rapports PDF, alertes, notifications système) via l’intégration du service **Brevo** (anciennement Sendinblue).

L’objectif est de garantir une **communication cohérente et traçable** avec les utilisateurs (parents et administrateurs) tout en gardant le contrôle sur les logs et la configuration d’envoi côté backend Symfony.

---

## 2. Actors

| Acteur          | Description                                                 |
| --------------- | ----------------------------------------------------------- |
| **Parent**      | Destinataire principal des rapports et alertes              |
| **Admin**       | Reçoit les notifications techniques ou de supervision       |
| **System HALO** | Déclencheur interne des e-mails (services, workers, CRON)   |
| **Brevo API**   | Fournisseur SMTP / Transactionnel utilisé pour l’envoi réel |

---

## 3. Preconditions

* Le compte **Brevo** est configuré et la clé API stockée dans les variables d’environnement (`BREVO_API_KEY`)
* Le service `MailerInterface` est configuré avec le transport Brevo (`brevo+api://...`)
* Le **module de génération de rapport (Phase 7)** est fonctionnel et produit un fichier PDF local ou S3
* Le **système de notifications** (Phase 6) est opérationnel
* Les modèles d’e-mails Twig sont créés et stylisés

---

## 4. Main Scenario (Nominal Flow)

| Étape | Action                                                     | Réaction du système                             |
| ----- | ---------------------------------------------------------- | ----------------------------------------------- |
| 1     | Le système génère un rapport hebdomadaire pour un groupe   | `ReportService` enregistre le fichier PDF       |
| 2     | `ReportMailer` est déclenché automatiquement               | Prépare le message via un template Twig         |
| 3     | Le service `MailerInterface` envoie l’e-mail via Brevo API | Transmission au serveur SMTP                    |
| 4     | Brevo confirme la livraison                                | Statut loggé dans `var/log/mailer.log`          |
| 5     | Le parent reçoit l’e-mail avec le PDF en pièce jointe      | Objet : “Votre rapport hebdomadaire HALO”       |
| 6     | En cas d’échec d’envoi                                     | Une nouvelle tentative ou fallback est exécutée |

---

## 5. Alternative Flows

| Cas                        | Description                         | Comportement                             |
| -------------------------- | ----------------------------------- | ---------------------------------------- |
| API key invalide           | Mauvaise clé Brevo ou quota dépassé | Log d’erreur + relance via fallback SMTP |
| Serveur Brevo indisponible | Timeout ou 500 API                  | Nouvelle tentative après 5 min           |
| Rapport manquant           | Le PDF n’a pas été généré           | Envoi d’un message sans pièce jointe     |
| Parent désinscrit          | Préférence d’e-mail désactivée      | Aucune action, log “email opt-out”       |
| Envoi manuel               | Admin déclenche un renvoi           | Route `/api/reports/{id}/resend`         |

---

## 6. Linked Entities

| Entité          | Description                                          |
| --------------- | ---------------------------------------------------- |
| `users`         | Contient l’adresse e-mail et le rôle du destinataire |
| `reports`       | Fichier joint et métadonnées (path, période, statut) |
| `alerts`        | Génère des notifications e-mail critiques            |
| `subscriptions` | Déclenche des e-mails d’expiration                   |
| `notifications` | Historique des notifications envoyées                |

---

## 7. Linked Endpoints

```
POST   /api/reports/{id}/resend
POST   /api/notifications/send
GET    /api/reports (vérification statut)
```

---

## 8. Expected Output

* Les e-mails sont envoyés automatiquement ou manuellement via API
* Les fichiers PDF sont joints correctement et identifiables
* Les logs contiennent les statuts de livraison
* Les erreurs sont capturées et relancées automatiquement
* Les parents reçoivent les rapports et alertes sans doublon

---

## 9. Postconditions

* Un enregistrement est créé dans les logs d’e-mail (`mailer.log`)
* Le rapport est marqué comme “sent” (`reports.sent_at`)
* L’utilisateur est notifié visuellement dans le dashboard
* Les échecs d’envoi sont gérés (retries ou fallback)

---

## 10. Dependencies

* Phase 6 : Notifications (Mercure)
* Phase 7 : Génération de rapports PDF
* Phase 9 : Abonnements et expiration (Stripe)
* Issue 28 : Intégration Brevo (Backend)

---

## 11. Notes techniques

* **Transport utilisé :** `brevo+api://<API_KEY>@default`
* **Service dédié :** `App\Service\Mailer\ReportMailer`
* **Modèles Twig :** `/templates/emails/`
* **Fichiers joints :** `/storage/reports/` ou `s3://halo-reports/`
* **Logs :** `var/log/mailer.log`
* **Fallback SMTP (optionnel)** : `smtp://localhost`

---

## 12. Future Extensions

* Ajout du suivi des e-mails (ouvertures, clics) via Brevo API
* Personnalisation des modèles selon le plan (Free / Pro)
* Gestion des préférences de notification utilisateur
* Envoi de rapports en lot (batch weekly)
* Support de templates transactionnels Brevo (ID template)

---

Projet HALO – Cas d’utilisation : **Email Integration (Brevo)**
Version : 1.0.0
Mise à jour : Novembre 2025