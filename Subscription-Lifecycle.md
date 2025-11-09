<h1>Use Case – Stripe Integration (Checkout + Webhooks)</h1>
<h2>1. Objective</h2>
<p>Mettre en place le <strong>flux complet d’abonnement et de paiement</strong> via <strong>Stripe</strong>, permettant aux parents de souscrire à un plan <strong>Pro</strong> ou <strong>Trial</strong>, et d’activer les fonctionnalités avancées du système HALO.<br>
Ce cas d’utilisation couvre la <strong>création de sessions de paiement</strong>, la <strong>gestion des webhooks Stripe</strong> et la <strong>synchronisation automatique</strong> des données d’abonnement et de facturation dans la base HALO.</p>
<p>L’objectif final : garantir une expérience fluide et sécurisée pour les utilisateurs tout en assurant la cohérence entre <strong>Stripe</strong> et le <strong>système interne</strong>.</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
Parent | Utilisateur souhaitant souscrire à un plan HALO Pro
Système HALO | Crée la session de paiement et synchronise les abonnements
Stripe | Gère le paiement, la facturation et envoie les webhooks
NotificationService / Email (Brevo) | Informe le parent du succès ou de l’échec du paiement


<hr>
<h2>7. Linked Endpoints</h2>
<pre><code>GET    /api/plans
POST   /api/stripe/create-session
POST   /api/stripe/webhook
GET    /api/subscriptions
GET    /api/payments
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Un parent peut initier et finaliser un paiement Stripe depuis HALO</p>
</li>
<li>
<p>Les données sont synchronisées en temps réel avec la base interne :</p>
<ul>
<li>
<p><code>subscriptions.status</code> = <code>active</code></p>
</li>
<li>
<p><code>payments.status</code> = <code>paid</code></p>
</li>
</ul>
</li>
<li>
<p>Une facture PDF Stripe est enregistrée dans <code>payments.invoice_pdf</code></p>
</li>
<li>
<p>Une notification est envoyée en cas de succès ou d’échec</p>
</li>
<li>
<p>Le frontend affiche la confirmation et les détails du plan</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p>L’abonnement du groupe est actif et relié au bon plan</p>
</li>
<li>
<p>Les détails du paiement sont stockés et traçables</p>
</li>
<li>
<p>Le webhook Stripe est validé et loggé</p>
</li>
<li>
<p>Le parent reçoit un email de confirmation</p>
</li>
<li>
<p>Le plan précédent (Free/Trial) est remplacé par <code>Pro</code></p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Issue 19 – <strong>Stripe Checkout Integration</strong></p>
</li>
<li>
<p>Issue 20 – <strong>Lifecycle &amp; Expiration Management</strong></p>
</li>
<li>
<p>Phase 5 – <strong>Abonnement &amp; Paiements</strong></p>
</li>
<li>
<p>Phase 8 – <strong>Emailing (Brevo Integration)</strong></p>
</li>
<li>
<p>Entity : <code>plans</code>, <code>subscriptions</code>, <code>payments</code>, <code>notifications</code></p>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>Librairie :</strong> <code>stripe/stripe-php</code></p>
</li>
<li>
<p><strong>Mode :</strong> Test (<code>https://checkout.stripe.com/test</code>)</p>
</li>
<li>
<p><strong>Webhook Endpoint :</strong> <code>/api/stripe/webhook</code></p>
</li>
<li>
<p><strong>Événements écoutés :</strong></p>
<ul>
<li>
<p><code>checkout.session.completed</code></p>
</li>
<li>
<p><code>invoice.payment_succeeded</code></p>
</li>
<li>
<p><code>customer.subscription.deleted</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Stockage :</strong></p>
<ul>
<li>
<p>Facture PDF → <code>/storage/invoices/</code> (local) → S3 (phase ultérieure)</p>
</li>
</ul>
</li>
<li>
<p><strong>Logs :</strong></p>
<ul>
<li>
<p><code>var/log/stripe.log</code></p>
</li>
<li>
<p>Informations : session_id, payment_intent, status, errors</p>
</li>
</ul>
</li>
</ul>
<h3>Exemple de payload webhook</h3>
<pre><code class="language-json">{
  "id": "evt_1P5ABCDEFghij1234",
  "type": "checkout.session.completed",
  "data": {
    "object": {
      "id": "cs_test_12345",
      "customer_email": "parent@halo.app",
      "subscription": "sub_ABC123",
      "payment_status": "paid"
    }
  }
}
</code></pre>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p>Activation du <strong>mode Live</strong> avec clés de production Stripe</p>
</li>
<li>
<p>Génération automatique de factures HALO (en plus de celles de Stripe)</p>
</li>
<li>
<p>Gestion des <strong>remboursements</strong> et <strong>paiements échoués</strong></p>
</li>
<li>
<p>Intégration du <strong>Customer Portal Stripe</strong> (modification/cancellation directe)</p>
</li>
<li>
<p>Support des <strong>paiements récurrents</strong> automatiques (renouvellement)</p>
</li>
<li>
<p>Dashboard admin pour suivi des revenus et statistiques</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : Stripe Integration (Checkout + Webhooks)</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>