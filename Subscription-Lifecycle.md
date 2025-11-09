<h1>Use Case – Lifecycle &amp; Expiration Management</h1>
<h2>1. Objective</h2>
<p>Mettre en place la <strong>gestion automatique du cycle de vie des abonnements</strong> dans HALO.<br>
Ce système vérifie chaque jour l’état des abonnements (Stripe et base locale) afin de :</p>
<ul>
<li>
<p><strong>expirer</strong> ceux arrivés à terme,</p>
</li>
<li>
<p><strong>rétrograder</strong> automatiquement les groupes concernés vers le plan <strong>Free</strong>,</p>
</li>
<li>
<p>et <strong>notifier</strong> les utilisateurs de tout changement d’état.</p>
</li>
</ul>
<p>L’objectif est d’assurer une <strong>cohérence continue</strong> entre le backend HALO, Stripe, et les droits des utilisateurs, sans intervention manuelle.</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
Système HALO (Worker / CRON) | Vérifie et met à jour les abonnements expirés
Parent | Reçoit une notification si son abonnement est expiré
Stripe | Source des informations réelles de paiement
NotificationService / Brevo | Envoie l’alerte d’expiration par email
Admin | Peut consulter les logs et les abonnements désactivés


<hr>
<h2>7. Linked Endpoints</h2>
<pre><code>POST   /api/stripe/webhook
GET    /api/subscriptions
GET    /api/subscriptions/expired
POST   /api/subscriptions/refresh
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Les abonnements expirés changent automatiquement de statut → <code>expired</code></p>
</li>
<li>
<p>Les groupes concernés basculent sur le plan <code>Free</code></p>
</li>
<li>
<p>Une notification d’expiration est envoyée au parent</p>
</li>
<li>
<p>Le système conserve une trace complète dans les logs</p>
</li>
<li>
<p>Aucune intervention manuelle n’est nécessaire</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p>Les abonnements obsolètes sont désactivés proprement</p>
</li>
<li>
<p>Les groupes expirés reviennent au plan <strong>Free</strong></p>
</li>
<li>
<p>Les parents ont été notifiés avec succès</p>
</li>
<li>
<p>Les logs journaliers sont archivés dans <code>/var/log/subscriptions.log</code></p>
</li>
<li>
<p>Le système reste cohérent avec Stripe</p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Use Case : <strong>Stripe Integration (Checkout + Webhooks)</strong></p>
</li>
<li>
<p>Phase 5 : <strong>Abonnement &amp; Paiements</strong></p>
</li>
<li>
<p>Phase 8 : <strong>Brevo Integration (emailing)</strong></p>
</li>
<li>
<p>Service : <code>NotificationService</code> opérationnel</p>
</li>
<li>
<p>Commande : <code>php bin/console halo:check-subscriptions</code></p>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>CRON recommandé :</strong></p>
<pre><code class="language-bash">0 3 * * * php /app/bin/console halo:check-subscriptions &gt;&gt; /app/var/log/subscriptions.log 2&gt;&amp;1
</code></pre>
</li>
<li>
<p><strong>Statuts d’abonnement pris en charge :</strong></p>
<ul>
<li>
<p><code>trialing</code></p>
</li>
<li>
<p><code>active</code></p>
</li>
<li>
<p><code>canceled</code></p>
</li>
<li>
<p><code>expired</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Logs enregistrés dans :</strong><br>
<code>/var/log/subscriptions.log</code></p>
</li>
<li>
<p><strong>Format de log :</strong></p>
<pre><code>[2025-11-10 03:00] Subscription #42 (group #5): trialing → expired
Notification envoyée à parent1@halo.app
</code></pre>
</li>
<li>
<p><strong>Worker / Queue (optionnel) :</strong><br>
Peut être remplacé par un <code>Messenger</code> Symfony pour exécution asynchrone.</p>
</li>
</ul>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p>Envoi automatique d’un <strong>rappel 24h avant expiration</strong></p>
</li>
<li>
<p>Rétablissement automatique après <strong>paiement Stripe réussi</strong></p>
</li>
<li>
<p>Intégration d’un <strong>dashboard d’abonnements admin</strong></p>
</li>
<li>
<p>Historique complet des transitions d’état (<code>SubscriptionLog</code>)</p>
</li>
<li>
<p>Ajout d’un <strong>job retry</strong> pour les échecs d’envoi email</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : Lifecycle &amp; Expiration Management</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>