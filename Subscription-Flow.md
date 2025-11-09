# Use Case – Subscription Flow

## 1. Objective

Gérer le **cycle de vie complet des abonnements** dans HALO :  
de la souscription initiale via **Stripe Checkout**, à l’activation du plan correspondant, jusqu’à l’expiration automatique et le retour au plan **Free**.

L’objectif est de garantir une expérience fluide pour le parent (paiement, activation, renouvellement) tout en maintenant la **cohérence entre Stripe et la base interne HALO**.

---

## 2. Actors

| Acteur | Description |
|--------|--------------|
| **Parent** | Utilisateur abonné, effectue le paiement |
| **Système HALO** | Gère le cycle de vie de l’abonnement |
| **Stripe** | Fournisseur de paiement externe |
| **NotificationService** | Informe le parent lors des changements de statut |

---

## 3. Preconditions

- Le **parent** dispose d’un compte HALO actif.  
- Le groupe familial est configuré et associé au parent.  
- Les **plans d’abonnement** (Free, Trial, Pro) sont présents dans la table `plans`.  
- L’intégration Stripe (mode test) est configurée : `STRIPE_SECRET_KEY` et `STRIPE_WEBHOOK_SECRET`.  
- Le backend expose les endpoints `/api/checkout` et `/api/stripe/webhook`.  

---

## 4. Main Scenario (Nominal Flow)

| Étape | Action du parent | Réaction du système |
|-------|------------------|---------------------|
| 1 | Le parent choisit un plan dans le tableau de bord | Appel `POST /api/checkout` avec `plan_id` |
| 2 | HALO crée une session Stripe Checkout | `stripe.checkout.sessions.create()` |
| 3 | Le parent est redirigé vers l’interface de paiement Stripe | Page Stripe hébergée (test mode) |
| 4 | Le paiement est validé | Stripe envoie un `checkout.session.completed` |
| 5 | HALO reçoit le webhook | `SubscriptionService` crée une entrée dans `subscriptions` |
| 6 | Le plan est activé (`status = active`) | `Group.plan_id` mis à jour |
| 7 | Une notification est envoyée | “Votre abonnement HALO est actif” |
| 8 | Lorsqu’un abonnement arrive à expiration | `halo:check-subscriptions` → `status = expired` |
| 9 | Le groupe repasse automatiquement en plan `Free` | `setGroupToFree()` exécuté |
| 10 | Le parent est notifié de l’expiration | Notification + email (Brevo si actif) |

---

## 5. Alternative Flows

| Cas | Description | Comportement |
|------|--------------|--------------|
| Paiement échoué | Refus Stripe | `status = failed`, notification d’échec |
| Webhook manquant | Timeout ou erreur réseau | Retente via Stripe dashboard |
| Annulation manuelle | Parent annule sur Stripe | Webhook `subscription_canceled` → downgrade |
| Expiration naturelle | Fin de période sans renouvellement | Script CRON → `expired` + retour Free |
| Remboursement | Annulé côté Stripe | Mise à jour en base + log dans `payments` |

---

## 6. Linked Entities

| Entité | Description |
|---------|--------------|
| `plans` | Catalogue des abonnements disponibles |
| `subscriptions` | Statut, période et plan actif |
| `groups` | Groupe lié à l’abonnement |
| `payments` | Historique des paiements Stripe |
| `notifications` | Alertes d’activation, expiration, annulation |

---

## 7. Linked Endpoints

```

POST   /api/checkout
POST   /api/stripe/webhook
GET    /api/subscriptions
GET    /api/plans

```

---

## 8. Expected Output

- Le parent peut :
  - choisir un plan (Free, Trial, Pro),
  - effectuer un paiement sécurisé via Stripe,
  - être automatiquement redirigé après succès,
  - recevoir une notification de confirmation.  
- En fin de cycle :
  - le statut devient `expired`,
  - le groupe repasse sur le plan `Free`,
  - les privilèges “Pro” sont désactivés.  

---

## 9. Postconditions

- Une entrée `subscription` est créée et liée au `group`.  
- Le plan actif du groupe est mis à jour.  
- Les paiements sont journalisés dans la table `payments`.  
- Les parents reçoivent une notification en cas d’activation, d’expiration ou d’annulation.  
- Le log `subscriptions.log` contient la trace complète des opérations.  

---

## 10. Dependencies

- Phase 5 – Paiement Stripe (Issue 19)  
- Phase 7 – Gestion du cycle de vie des abonnements (Issue 20)  
- Phase 8 – Notifications et Brevo intégrées  
- Tables `plans`, `subscriptions`, `payments` créées (MLD)  

---

## 11. Notes techniques

- **Backend :** Symfony + Stripe PHP SDK  
- **Frontend :** React (Stripe.js + Checkout redirect)  
- **Webhooks :** `/api/stripe/webhook`  
- **CRON Command :** `halo:check-subscriptions` (quotidien)  
- **Notification :** `subscription_activated`, `subscription_expired`  
- **Logs :** `var/log/subscriptions.log`  
- **Mode test Stripe :** activé pour tous les paiements MVP  
- **Stockage :** factures dans `/storage/invoices/` → futur S3  

---

## 12. Future Extensions

- Passage au mode **production Stripe**  
- Ajout d’une **page d’historique des paiements** dans le dashboard  
- Support du **renouvellement automatique** (Stripe `invoice.payment_succeeded`)  
- Envoi automatique de la **facture PDF** par Brevo  
- Migration des factures PDF vers **S3 Storage**  

---

Projet HALO – Cas d’utilisation : Subscription Flow  
Version : 1.0.0  
Mise à jour : Novembre 2025