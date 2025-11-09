<h1>Use Case – Group Management</h1>
<h2>1. Objective</h2>
<p>Permettre aux <strong>parents</strong> et <strong>administrateurs</strong> de créer, gérer et organiser les <strong>groupes familiaux</strong> (ou organisations) dans HALO.<br>
Un <strong>groupe</strong> représente l’unité principale de supervision : il relie les comptes utilisateurs (parents, enfants) et centralise les alertes, rapports et abonnements.</p>
<p>L’objectif est d’assurer une <strong>gestion simple et sécurisée</strong> des membres tout en maintenant la cohérence avec le modèle de données (<code>groups</code>, <code>users</code>, <code>subscriptions</code>).</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
Parent | Crée et administre un groupe familial
Child | Membre supervisé du groupe
Admin (système) | Peut consulter ou modifier tout groupe
HALO API | Gère la création, la validation et la mise à jour des entités
Stripe / SubscriptionService | Gère le plan actif du groupe


<hr>
<h2>7. Linked Endpoints</h2>
<pre><code>GET     /api/groups
POST    /api/groups
GET     /api/groups/{id}
PATCH   /api/groups/{id}
DELETE  /api/groups/{id}
POST    /api/groups/{id}/invite
PATCH   /api/groups/join
GET     /api/groups/{id}/members
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Les groupes sont créés, modifiés et supprimés correctement</p>
</li>
<li>
<p>Les membres sont correctement associés (<code>group_id</code> mis à jour)</p>
</li>
<li>
<p>Le parent voit tous les membres dans le tableau de bord</p>
</li>
<li>
<p>Les enfants héritent des paramètres du groupe (alert_frequency, plan actif)</p>
</li>
<li>
<p>L’abonnement Stripe est lié automatiquement lors de l’activation Pro</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p><code>groups</code> et <code>users</code> synchronisés</p>
</li>
<li>
<p><code>subscriptions</code> mis à jour si changement de plan</p>
</li>
<li>
<p>Invitations expirées nettoyées automatiquement</p>
</li>
<li>
<p>Le groupe reste cohérent même après suppression d’un membre</p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Phase 2 : Authentification &amp; Rôles utilisateurs</p>
</li>
<li>
<p>Phase 3 : Synchronisation et alertes opérationnelles</p>
</li>
<li>
<p>Phase 5 : Abonnements Stripe / Free plan</p>
</li>
<li>
<p>Phase 9 : Rapports hebdomadaires</p>
</li>
<li>
<p>Entités : <code>groups</code>, <code>users</code>, <code>subscriptions</code></p>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>Frontend :</strong> React + MUI (<code>/pages/groups</code>)</p>
</li>
<li>
<p><strong>Backend :</strong> Symfony (REST API + Doctrine ORM)</p>
</li>
<li>
<p><strong>Relations :</strong> <code>Group</code> ↔ <code>User (ManyToOne)</code></p>
</li>
<li>
<p><strong>Validation :</strong> Symfony Validator (nom unique par owner)</p>
</li>
<li>
<p><strong>Sécurité :</strong> JWT + Policy “group_owner” pour les actions critiques</p>
</li>
<li>
<p><strong>Stockage :</strong> Local / base de données uniquement (pas de fichiers)</p>
</li>
</ul>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p>Ajout d’un <strong>rôle co-parent</strong> (accès partagé)</p>
</li>
<li>
<p>Possibilité de <strong>transférer la propriété</strong> du groupe</p>
</li>
<li>
<p>Gestion d’<strong>organisations</strong> (non familiales)</p>
</li>
<li>
<p>Tableau d’audit : historique des invitations et changements de rôles</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : Group Management</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>