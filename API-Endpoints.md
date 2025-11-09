<html><body>
<!--StartFragment--><html><head></head><body><h1>Use Case – API Endpoints Overview</h1>
<h2>1. Objective</h2>
<p>Fournir une vue unifiée et structurée de toutes les routes de l'API HALO, afin de :</p>
<ul>
<li>faciliter le développement frontend et l'intégration avec des services externes,</li>
<li>centraliser la documentation technique,</li>
<li>et assurer la cohérence REST à travers tous les modules (auth, alertes, paiements, rapports, IA, etc.).</li>
</ul>
<p>Ce document fait le lien entre les use cases fonctionnels et leurs implémentations API dans Symfony.</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
Frontend React (MUI) | Consomme les endpoints REST
Admin / Parent / Enfant | Utilisateurs authentifiés via JWT
Système HALO Backend | Fournit les endpoints REST
Swagger / API Platform Doc | Interface de documentation et test des routes


<hr>
<h2>7. Expected Output</h2>
<ul>
<li>Documentation Swagger complète et versionnée</li>
<li>Tests Postman/Swagger validés</li>
<li>Cohérence des schémas JSON de réponse</li>
<li>Codes d'erreur normalisés (<code>400</code>, <code>401</code>, <code>403</code>, <code>404</code>, <code>500</code>)</li>
<li>Pagination et filtres opérationnels</li>
</ul>
<hr>
<h2>8. Postconditions</h2>
<ul>
<li>L'API est stable et documentée</li>
<li>Les endpoints sont alignés sur les use cases HALO</li>
<li>Les rôles et droits sont correctement appliqués</li>
<li>Le frontend peut consommer les routes sans dépendance externe</li>
</ul>
<hr>
<h2>9. Dependencies</h2>
<ul>
<li>Phase 1 → Authentification &amp; Base Docker</li>
<li>Phase 3 → Synchronisation et Analyse IA</li>
<li>Phase 4 → Rapports</li>
<li>Phase 5 → Stripe et Abonnements</li>
<li>Phase 8 → Notifications &amp; Emailing</li>
</ul>
<hr>
<h2>10. Notes techniques</h2>
<ul>
<li><strong>Format de réponse standardisé :</strong>
<pre><code class="language-json">{  "success": true,  "data": {},  "message": "Opération réussie"}
</code></pre></li>
<li><strong>Documentation :</strong> accessible via <code>/api/docs</code></li>
<li><strong>Authentification :</strong> Bearer Token (JWT)</li>
<li><strong>Versioning :</strong> endpoints versionnés à partir de <code>/api/v1/...</code></li>
<li><strong>Pagination :</strong>
<pre><code>GET /api/contents?page=2&amp;limit=10
</code></pre></li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d'utilisation : API Endpoints Overview</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p></body></html><!--EndFragment-->
</body>
</html>