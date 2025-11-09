<h1>Use Case – CleverCloud Deployment</h1>
<h2>1. Objective</h2>
<p>Mettre en place et documenter le <strong>déploiement continu du projet HALO sur CleverCloud</strong>, afin d’assurer :</p>
<ul>
<li>
<p>la <strong>stabilité des environnements</strong> (<code>dev</code>, <code>staging</code>, <code>prod</code>),</p>
</li>
<li>
<p>le <strong>déploiement automatisé</strong> via GitHub Actions,</p>
</li>
<li>
<p>et la <strong>surveillance post-déploiement</strong> (logs, santé, variables d’environnement).</p>
</li>
</ul>
<p>L’objectif est de disposer d’une <strong>chaîne de livraison fiable et reproductible</strong>, sans intervention manuelle après validation du code.</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
Développeur / Mainteneur | Déclenche le déploiement via main
GitHub Actions (CI/CD) | Lance automatiquement la pipeline de build et push
CleverCloud Platform | Héberge le backend, frontend et services associés
SystemService | Vérifie l’état post-déploiement (logs, uptime)


<hr>
<h2>7. Linked Endpoints</h2>
<pre><code>GET    /api/system/status
GET    /api/system/logs
POST   /api/system/redeploy (optionnel – via Admin Panel)
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Déploiement automatique déclenché à chaque <code>merge</code> sur <code>main</code></p>
</li>
<li>
<p>Build validé et testé avant mise en ligne</p>
</li>
<li>
<p>Instances CleverCloud redémarrées sans erreur</p>
</li>
<li>
<p>Logs déployés accessibles (<code>clever logs</code>)</p>
</li>
<li>
<p>Notification confirmant la réussite du déploiement</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p>La nouvelle version du code est active en production</p>
</li>
<li>
<p>Les anciens conteneurs sont arrêtés proprement</p>
</li>
<li>
<p>Les variables d’environnement sont inchangées</p>
</li>
<li>
<p>Les administrateurs sont notifiés via Mercure</p>
</li>
<li>
<p>Le rapport CI/CD est archivé dans GitHub Actions</p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Issue 38 : <strong>CI/CD GitHub Actions (tests + qualité)</strong></p>
</li>
<li>
<p>Phase 10 : <strong>Finalisation &amp; Documentation du projet HALO</strong></p>
</li>
<li>
<p>Use Case : <strong>System Monitoring</strong> (vérification post-déploiement)</p>
</li>
<li>
<p>CleverCloud apps et addons configurés :</p>
<ul>
<li>
<p>MySQL</p>
</li>
<li>
<p>Redis</p>
</li>
<li>
<p>Mercure Hub</p>
</li>
<li>
<p>Object Storage (S3 compatible)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>Commandes clés :</strong></p>
<pre><code class="language-bash">clever login --token $CLEVER_TOKEN
clever deploy
clever logs -f
clever restart
</code></pre>
</li>
<li>
<p><strong>Fichiers concernés :</strong></p>
<ul>
<li>
<p><code>.github/workflows/deploy.yml</code></p>
</li>
<li>
<p><code>clever.json</code> (configuration CleverCloud)</p>
</li>
<li>
<p><code>.env.prod</code> (variables sensibles)</p>
</li>
</ul>
</li>
<li>
<p><strong>Exemple de workflow GitHub Actions :</strong></p>
<pre><code class="language-yaml">name: Deploy to CleverCloud
on:
  push:
    branches: [ "main" ]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Clever Tools
        run: npm install -g clever-tools
      - name: Deploy
        run: clever deploy --token ${{ secrets.CLEVER_TOKEN }}
</code></pre>
</li>
<li>
<p><strong>Stratégie de rollback :</strong></p>
<ul>
<li>
<p>Tag GitHub automatique (<code>v1.x</code>)</p>
</li>
<li>
<p><code>clever rollback</code> possible si bug détecté</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p>Déploiement automatique <strong>staging → production</strong> via validation manuelle</p>
</li>
<li>
<p>Ajout de <strong>health checks automatisés</strong> post-déploiement</p>
</li>
<li>
<p>Intégration Slack / Discord pour notifications CI/CD</p>
</li>
<li>
<p>Sauvegarde automatique des logs CleverCloud sur S3</p>
</li>
<li>
<p>Support multi-env (<code>halo-dev</code>, <code>halo-prod</code>, <code>halo-ai</code>)</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : CleverCloud Deployment</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>