<h1>Use Case – System Monitoring</h1>
<h2>1. Objective</h2>
<p>Mettre en place le <strong>module de supervision système HALO</strong>, permettant aux administrateurs de surveiller l’état général de la plateforme :</p>
<ul>
<li>
<p>disponibilité des <strong>services internes</strong> (API, workers, Mercure, Brevo, Stripe, S3),</p>
</li>
<li>
<p><strong>état des files d’attente</strong> (jobs IA, e-mails, synchronisation),</p>
</li>
<li>
<p><strong>journalisation</strong> des erreurs et des événements critiques.</p>
</li>
</ul>
<p>L’objectif est d’assurer la <strong>stabilité, la traçabilité et la maintenance proactive</strong> du système, afin de garantir la qualité de service du MVP HALO.</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
Admin (système) | Consulte le tableau de bord de supervision
HALO Backend | Fournit les indicateurs système
Workers / Messenger | Exécutent les tâches asynchrones
Mercure Hub | Diffuse les événements en temps réel
External Services (Stripe, Brevo, S3) | Points de contrôle d’intégration


<hr>
<h2>7. Linked Endpoints</h2>
<pre><code>GET    /api/system/status
GET    /api/system/logs
POST   /api/system/check/{service}
GET    /api/system/metrics
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Tableau clair des statuts des services internes et externes</p>
</li>
<li>
<p>Visualisation des métriques (CPU, mémoire, uptime, queue size)</p>
</li>
<li>
<p>Liste des dernières erreurs avec timestamp et contexte</p>
</li>
<li>
<p>Possibilité de lancer des tests manuels depuis l’interface admin</p>
</li>
<li>
<p>Notification automatique en cas d’incident critique</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p>Les incidents sont détectés et journalisés</p>
</li>
<li>
<p>Les notifications sont envoyées aux admins concernés</p>
</li>
<li>
<p>Les métriques sont actualisées toutes les 60 secondes</p>
</li>
<li>
<p>Les logs sont archivés automatiquement pour conservation</p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Phase 7 : Worker Messenger opérationnel</p>
</li>
<li>
<p>Phase 8 : Intégrations externes (Brevo, Stripe, S3)</p>
</li>
<li>
<p>Issue 35 : CI/CD GitHub Actions actifs</p>
</li>
<li>
<p>Use Case : Logs &amp; Maintenance (complément)</p>
</li>
<li>
<p>Permissions admin configurées (JWT Role: <code>ROLE_ADMIN</code>)</p>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>Backend :</strong> Symfony 7 + Monolog + HealthCheckService</p>
</li>
<li>
<p><strong>Frontend :</strong> React + MUI + Recharts (graphes uptime &amp; queues)</p>
</li>
<li>
<p><strong>Workers :</strong> Vérification via <code>bin/console messenger:stats</code></p>
</li>
<li>
<p><strong>Metrics :</strong></p>
<ul>
<li>
<p>Uptime : <code>system.uptime</code></p>
</li>
<li>
<p>Queue length : <code>messenger.queues.pending</code></p>
</li>
<li>
<p>External checks : ping vers endpoints publics (Mercure, S3, Brevo)</p>
</li>
</ul>
</li>
<li>
<p><strong>Logging :</strong></p>
<ul>
<li>
<p>Dossiers : <code>/var/log/system.log</code>, <code>/var/log/mistral.log</code>, <code>/var/log/subscriptions.log</code></p>
</li>
<li>
<p>Rotation via Monolog (7 jours)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p>Ajout d’un <strong>historique de disponibilité</strong> (graphiques 24h/7j)</p>
</li>
<li>
<p>Dashboard <strong>temps réel via WebSocket/Mercure</strong></p>
</li>
<li>
<p>Auto-restart de worker en cas d’inactivité</p>
</li>
<li>
<p>Intégration avec <strong>Grafana / Prometheus</strong> pour observabilité complète</p>
</li>
<li>
<p>Export CSV des métriques et logs</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : System Monitoring</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>