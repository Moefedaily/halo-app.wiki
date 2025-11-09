<html><body>
<!--StartFragment--><html><head></head><body><h1>Development Standards – HALO Project</h1>
<p>Ce document définit les <strong>standards de développement du projet HALO</strong>, pour garantir la qualité, la cohérence et la maintenabilité du code à long terme.</p>
<p>Ces règles s'appliquent à l'ensemble de l'équipe, que ce soit pour le <strong>backend Symfony</strong>, le <strong>frontend React</strong>, ou les workflows <strong>CI/CD GitHub Actions</strong>.</p>
<hr>
<h2>1. Structure générale du code</h2>
<h3>Backend – Symfony</h3>
<ul>
<li>Code source dans <code>/src</code></li>
<li>Respect du pattern <strong>Controller → Service → Repository</strong></li>
<li>Utilisation stricte de <strong>DTOs / JsonPresenter</strong> pour les réponses API</li>
<li>Logique métier <strong>jamais dans les contrôleurs</strong></li>
<li>Tests unitaires pour chaque service métier</li>
</ul>
<p>Arborescence :</p>
<pre><code>src/
├── Controller/
├── Entity/
├── Repository/
├── Service/
├── Security/
├── Command/
├── Message/
├── MessageHandler/
├── EventListener/
└── ...
</code></pre>
<h3>Frontend – React (Vite + MUI)</h3>
<ul>
<li>Code source dans <code>assets/react/src/</code></li>
<li>Architecture modulaire avec séparation claire :</li>
</ul>
<pre><code>assets/react/src/
├── pages/
├── components/
├── api/
├── context/
├── hooks/
├── styles/
└── routes/
</code></pre>
<ul>
<li>Utilisation de <strong>React Context API</strong> pour la gestion d'état global (Auth, UI)</li>
<li>Style : <strong>Material UI (MUI)</strong> + thème clair/sombre</li>
<li>Utilisation de <strong>React Query ou SWR</strong> pour la mise en cache API</li>
</ul>
<hr>
<h2>2. Conventions de nommage</h2>

Élément | Convention | Exemple
-- | -- | --
Classes PHP | PascalCase | ReportService, UserRepository
Fichiers PHP | PascalCase | ReportService.php
Méthodes | camelCase | generateReport(), sendEmail()
Variables | camelCase | $userEmail, $subscriptionStatus
Constantes | UPPER_CASE | REPORT_STATUS_READY
Routes API | kebab-case | /api/user/login, /api/reports/generate
Composants React | PascalCase | AlertCard.tsx, DashboardPage.tsx
Hooks React | use prefix | useAuth(), useNotifications()


<h3>Objectif</h3>
<ul>
<li>Couverture minimale : <strong>80 %</strong></li>
<li>Aucun test cassé sur <code>main</code></li>
<li>CI bloquante si échec de tests</li>
</ul>
<hr>
<h2>8. Sécurité &amp; bonnes pratiques</h2>
<ul>
<li>Hachage des mots de passe : <strong>Argon2id</strong></li>
<li>Toujours utiliser des requêtes préparées (Doctrine)</li>
<li>Ne jamais exposer de secret dans le code</li>
<li>Vérifier les autorisations avec <strong>Voter / Security</strong></li>
<li>Valider les entrées utilisateur via <strong>Symfony Validator</strong></li>
<li>Supprimer les données sensibles (RGPD)</li>
<li>Désactiver <code>APP_DEBUG</code> en production</li>
</ul>
<hr>
<h2>9. CI/CD &amp; Intégration Continue</h2>
<p>Pipeline GitHub Actions (<code>.github/workflows/ci.yml</code>) :</p>
<ol>
<li>Checkout du code</li>
<li>Installation des dépendances backend &amp; frontend</li>
<li>Lint PHP + JS</li>
<li>Tests PHPUnit + Jest</li>
<li>PHPStan + ESLint</li>
<li>Déploiement CleverCloud</li>
</ol>
<p>Statut :</p>
<ul>
<li> Vert = merge autorisé</li>
<li> Rouge = blocage de la PR</li>
</ul>
<hr>
<h2>10. Documentation &amp; suivi</h2>
<ul>
<li>Chaque feature → 1 issue GitHub</li>
<li>Description claire (objectif, critères, tâches)</li>
<li>Documentation Swagger auto-générée (<code>/api/docs</code>)</li>
<li>Wiki mis à jour à chaque phase majeure :
<ul>
<li>Architecture</li>
<li>Setup &amp; Installation</li>
<li>Roadmap</li>
<li>MLD &amp; Endpoints</li>
<li>Storage S3</li>
<li>Use cases</li>
</ul>
</li>
</ul>
<hr>
<h2>11. Exemple de PR (Pull Request)</h2>
<p><strong>Titre :</strong></p>
<pre><code>feat(reports): implement S3 upload service
</code></pre>
<p><strong>Description :</strong></p>
<pre><code>### Objectifs
- Ajouter service de stockage S3
- Envoyer les rapports PDF automatiquement après génération
- Mettre à jour la configuration .env pour S3 credentials

### Tests
- Génération de rapport OK
- Upload S3 OK
- Téléchargement public OK
</code></pre>
<hr>
<h2>12. Checklist de livraison</h2>
<p>Avant de merger dans <code>main</code> :</p>
<ul>
<li>[ ] Lint backend &amp; frontend → OK</li>
<li>[ ] Tests unitaires &amp; fonctionnels → verts</li>
<li>[ ] Code revu par 1 autre dev</li>
<li>[ ] Docs mises à jour (README + Swagger)</li>
<li>[ ] CI GitHub Actions → OK</li>
<li>[ ] Secrets validés (env, CleverCloud, Stripe, Brevo)</li>
</ul>
<hr>
<p><strong>Projet HALO – Standards de développement (v1.0.0)</strong></p></body></html><!--EndFragment-->
</body>
</html>