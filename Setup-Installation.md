<html><body>
<!--StartFragment--><html><head></head><body><h1>Setup &amp; Installation</h1>
<p>Ce guide décrit la procédure complète pour installer et exécuter le projet <strong>HALO</strong> en local à l'aide de <strong>Docker</strong> et <strong>Makefile</strong>, incluant la configuration du backend (Symfony), du frontend (React), de la base de données (MySQL), et des services temps réel (Mercure).</p>
<hr>
<h2>Prérequis</h2>
<p>Avant de commencer, assurez-vous d'avoir installé :</p>
<ul>
<li><strong>Docker</strong> ≥ 24.x</li>
<li><strong>Docker Compose</strong> ≥ 2.x</li>
<li><strong>Make</strong> (GNU Make)</li>
<li><strong>Node.js</strong> ≥ 18.x</li>
<li><strong>Yarn</strong> ≥ 1.22</li>
<li><strong>PHP</strong> ≥ 8.3 (pour exécuter les commandes locales facultatives)</li>
</ul>
<hr>
<h2>Structure principale</h2>
<p>Le projet est organisé de la manière suivante :</p>
<pre><code>halo/
├── src/                # Backend Symfony
├── assets/react/       # Frontend React (Vite + MUI)
├── docker/             # Configuration Docker
├── public/             # Point d'entrée (index.php)
├── storage/            # Fichiers générés (PDF, logs, etc.)
├── docker-compose.yml  # Orchestration Docker
├── Makefile            # Commandes de build et maintenance
├── .env                # Configuration d'environnement
└── README.md
</code></pre>
<hr>
<h2>Étape 1 : Cloner le projet</h2>
<pre><code class="language-bash">git clone https://github.com/Moefedaily/halo-app
cd halo
</code></pre>
<hr>
<h2>Étape 2 : Créer le fichier <code>.env</code></h2>
<p>Un exemple est fourni sous le nom <code>.env.example</code>.</p>
<p>Copiez-le puis ajustez les variables principales :</p>
<pre><code class="language-bash">cp .env.example .env
</code></pre>
<p>Variables importantes :</p>
<pre><code>APP_ENV=dev
APP_SECRET=your_secret_key_here

DATABASE_URL=mysql://root:root@mysql:3306/halo_db
MERCURE_PUBLISH_URL=http://mercure/.well-known/mercure
MERCURE_SUBSCRIBE_URL=http://localhost/.well-known/mercure
STRIPE_SECRET_KEY=sk_test_xxxxx
BREVO_API_KEY=xkeysib-xxxxxx
S3_BUCKET=halo-reports
S3_ACCESS_KEY=your_minio_key
S3_SECRET_KEY=your_minio_secret
S3_ENDPOINT=http://minio:9000
</code></pre>
<hr>
<h2>Étape 3 : Démarrer les services Docker</h2>
<h3>Lancer l'environnement complet :</h3>
<pre><code class="language-bash">make start
</code></pre>
<p>Cela démarre :</p>
<ul>
<li>PHP (Symfony API)</li>
<li>MySQL</li>
<li>Nginx (frontend + backend)</li>
<li>Mercure (notifications)</li>
<li>MinIO (stockage local)</li>
<li>Worker (Symfony Messenger)</li>
</ul>
<h3>Vérifier les conteneurs :</h3>
<pre><code class="language-bash">docker ps
</code></pre>
<p>Services disponibles :</p>
<ul>
<li>API Symfony → http://localhost:8080/api</li>
<li>React App → http://localhost:5173</li>
<li>Mercure Hub → http://localhost/.well-known/mercure</li>
<li>phpMyAdmin → http://localhost:8081</li>
</ul>
<hr>
<h2>Étape 4 : Installer les dépendances</h2>
<h3>Backend</h3>
<pre><code class="language-bash">docker exec -it halo_app bash
composer install
php bin/console doctrine:migrations:migrate
php bin/console doctrine:fixtures:load
exit
</code></pre>
<h3>Frontend</h3>
<pre><code class="language-bash">cd assets/react
yarn install
yarn dev
</code></pre>
<hr>
<h2>Étape 5 : Vérification de l'installation</h2>
<h3>Tester l'API</h3>
<pre><code class="language-bash">curl http://localhost:8080/api/health
</code></pre>
<p>Résultat attendu :</p>
<pre><code class="language-json">{ "status": "ok", "service": "halo-api" }
</code></pre>
<h3>Tester le Frontend</h3>
<p>Accédez à http://localhost:5173<br>
Vous devriez voir l'interface HALO avec l'écran de connexion.</p>
<hr>
<h2>Étape 6 : Commandes Makefile</h2>

Commande | Description
-- | --
make start | Démarre l'environnement complet
make stop | Arrête tous les conteneurs
make build | Reconstruit les images Docker
make logs | Affiche les logs en direct
make shell | Accède au conteneur principal Symfony
make db | Accède au conteneur MySQL
make test | Lance les tests backend
make clean | Supprime les volumes et reconstruit proprement


<hr>
<h2>Étape 7 : Données initiales</h2>
<p>Le projet inclut des <strong>fixtures</strong> pour générer un jeu de données minimal :</p>
<ul>
<li>1 groupe ("Famille Durand")</li>
<li>2 utilisateurs (Parent / Enfant)</li>
<li>1 compte Instagram (mocké)</li>
<li>3 contenus analysés</li>
<li>2 alertes de test</li>
</ul>
<p>Les données sont chargées automatiquement par la commande :</p>
<pre><code class="language-bash">php bin/console doctrine:fixtures:load
</code></pre>
<hr>
<h2>Étape 8 : Configuration Mercure</h2>
<p>Mercure est configuré par défaut via Docker :</p>
<pre><code>MERCURE_PUBLISH_URL=http://mercure/.well-known/mercure
MERCURE_JWT_SECRET=halo_mercure_secret
</code></pre>
<p>Test de publication :</p>
<pre><code class="language-bash">curl -X POST -d "topic=halo/test" -d "data=hello" -H "Authorization: Bearer halo_mercure_secret" http://localhost/.well-known/mercure
</code></pre>
<hr>
<h2>Étape 9 : Accès à MinIO (stockage local S3)</h2>
<p>URL : http://localhost:9000<br>
Identifiants (par défaut) :</p>
<pre><code>Access Key: your_minio_key
Secret Key: your_minio_secret
</code></pre>
<p>Les rapports PDF et factures sont stockés dans le bucket <code>halo-reports</code>.</p>
<hr>
<h2>Étape 10 : Tests et validation</h2>
<h3>Tests backend</h3>
<pre><code class="language-bash">php bin/phpunit
</code></pre>
<h3>Tests frontend</h3>
<pre><code class="language-bash">yarn test
</code></pre>
<h3>Linter et qualité</h3>
<pre><code class="language-bash">composer lint
yarn lint
</code></pre>
<hr>
<h2>Étape 11 : Arrêt et nettoyage</h2>
<pre><code class="language-bash">make stop
make clean
</code></pre>
<hr>
<h2>Déploiement (aperçu)</h2>
<p>Le déploiement se fait via :</p>
<ul>
<li><strong>CleverCloud</strong> (PHP + Node)</li>
<li><strong>CI/CD GitHub Actions</strong></li>
<li><strong>S3 (MinIO ou AWS)</strong> pour stockage</li>
<li><strong>Brevo</strong> pour l'envoi des rapports PDF</li>
</ul>
<p>Les détails sont disponibles dans la page :<br>
<a>CI/CD &amp; Déploiement CleverCloud</a></p>
<hr>
<p><strong>Projet HALO – Guide d'installation locale (v1.0.0)</strong></p></body></html><!--EndFragment-->
</body>
</html>