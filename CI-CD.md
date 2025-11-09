<h1>Use Case – GitHub Actions CI/CD</h1>
<h2>1. Objective</h2>
<p>Mettre en place une <strong>chaîne d’intégration et de déploiement continus (CI/CD)</strong> basée sur <strong>GitHub Actions</strong>, afin de :</p>
<ul>
<li>
<p>garantir la <strong>qualité du code</strong> (lint, tests, analyse statique),</p>
</li>
<li>
<p><strong>automatiser les builds</strong> backend et frontend,</p>
</li>
<li>
<p>et <strong>déclencher le déploiement</strong> sur CleverCloud après validation.</p>
</li>
</ul>
<p>L’objectif est d’assurer une <strong>stabilité et une cohérence continues</strong> entre les environnements de développement, d’intégration et de production HALO.</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
Développeur | Pousse du code sur les branches dev ou main
GitHub Actions | Exécute automatiquement les pipelines de test et déploiement
CleverCloud | Reçoit la livraison finale du build
Admin / Mainteneur | Supervise la qualité, lit les logs et valide les PR


<hr>
<h2>7. Linked Endpoints</h2>
<p>Aucun endpoint direct API HALO — process entièrement géré côté GitHub.<br>
Cependant, les endpoints HALO suivants sont utilisés pour <strong>vérification post-déploiement</strong> :</p>
<pre><code>GET    /api/system/status
GET    /api/system/logs
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Lint, tests et analyse statique automatiques à chaque commit</p>
</li>
<li>
<p>Badge “Build passing” et “Coverage” affichés dans le README</p>
</li>
<li>
<p>Rapport de couverture généré par Codecov</p>
</li>
<li>
<p>Déploiement automatique sur CleverCloud après merge</p>
</li>
<li>
<p>Logs complets accessibles dans l’onglet GitHub Actions</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p>Les pipelines CI/CD passent sans erreur</p>
</li>
<li>
<p>Le code sur <code>main</code> est testé, validé et déployé</p>
</li>
<li>
<p>La version courante du MVP HALO est disponible en production</p>
</li>
<li>
<p>Les développeurs reçoivent les notifications de succès ou d’échec</p>
</li>
<li>
<p>Les badges README reflètent l’état réel du projet</p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Issue 38 – <strong>CI/CD GitHub Actions (Tests + Qualité Automatique)</strong></p>
</li>
<li>
<p>Use Case – <strong>CleverCloud Deployment</strong></p>
</li>
<li>
<p>Phase 10 – <strong>Finalisation &amp; Documentation</strong></p>
</li>
<li>
<p>Use Case – <strong>System Monitoring</strong> (pour vérifier le statut post-déploiement)</p>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>Fichier CI principal :</strong> <code>.github/workflows/ci.yml</code></p>
</li>
<li>
<p><strong>Stack testée :</strong></p>
<ul>
<li>
<p>PHP 8.3 (Symfony)</p>
</li>
<li>
<p>Node 18 (React)</p>
</li>
<li>
<p>MySQL 8 (conteneur)</p>
</li>
</ul>
</li>
<li>
<p><strong>Jobs :</strong></p>
<ul>
<li>
<p>Lint PHP / JS</p>
</li>
<li>
<p>Tests backend / frontend</p>
</li>
<li>
<p>Analyse statique PHPStan</p>
</li>
<li>
<p>Upload couverture → Codecov</p>
</li>
<li>
<p>Déploiement CleverCloud (<code>deploy.yml</code>)</p>
</li>
</ul>
</li>
</ul>
<h3>Exemple de job CI simplifié</h3>
<pre><code class="language-yaml">name: HALO CI
on:
  push:
    branches: [ "dev", "main" ]
  pull_request:
    branches: [ "main" ]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: halo_test
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: 8.3
      - run: cd src &amp;&amp; composer install --no-interaction
      - run: cd src &amp;&amp; composer test
      - uses: actions/setup-node@v4
        with:
          node-version: 18
      - run: cd assets &amp;&amp; yarn install --frozen-lockfile &amp;&amp; yarn test
</code></pre>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p><strong>Multi-environnement CI/CD</strong> : <code>dev</code>, <code>staging</code>, <code>prod</code></p>
</li>
<li>
<p><strong>Rapports automatiques</strong> sur Slack / Discord</p>
</li>
<li>
<p><strong>Analyse de sécurité</strong> (Dependabot, Trivy)</p>
</li>
<li>
<p><strong>Tests E2E Cypress</strong> intégrés dans la pipeline</p>
</li>
<li>
<p><strong>Versioning automatique</strong> (bump + changelog + tag)</p>
</li>
<li>
<p><strong>Rollback automatique</strong> en cas de build cassé</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : GitHub Actions CI/CD</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>