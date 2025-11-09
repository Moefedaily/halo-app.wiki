<h1>Use Case – Logs &amp; Maintenance</h1>
<h2>1. Objective</h2>
<p>Mettre en place le <strong>système de gestion et maintenance des journaux HALO</strong>, permettant de :</p>
<ul>
<li>
<p><strong>Centraliser</strong> tous les logs (API, IA, Workers, Notifications, etc.)</p>
</li>
<li>
<p><strong>Faciliter le diagnostic</strong> en cas d’erreur ou de panne</p>
</li>
<li>
<p><strong>Automatiser la rotation et la purge</strong> des fichiers volumineux</p>
</li>
<li>
<p><strong>Offrir une interface d’inspection</strong> dans le panneau administrateur</p>
</li>
</ul>
<p>Ce module complète le <strong>System Monitoring</strong> et garantit une <strong>observabilité complète</strong> de la plateforme HALO.</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
Admin | Consulte les logs et déclenche les actions de maintenance
SystemService | Centralise la gestion des journaux
Monolog | Gère l’écriture et la rotation automatique des logs
Worker Messenger | Source principale des logs d’activité asynchrone
GitHub Actions | Historique des builds et déploiements


<hr>
<h2>7. Linked Endpoints</h2>
<pre><code>GET    /api/system/logs
GET    /api/system/logs/{filename}
GET    /api/system/logs/{filename}/download
DELETE /api/system/logs/cleanup
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Liste des fichiers de log avec taille et date</p>
</li>
<li>
<p>Affichage des logs récents (console-like)</p>
</li>
<li>
<p>Téléchargement des fichiers complets</p>
</li>
<li>
<p>Nettoyage automatique ou manuel des anciens logs</p>
</li>
<li>
<p>Notification si erreur critique détectée</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p>Les fichiers obsolètes sont supprimés</p>
</li>
<li>
<p>Les logs critiques sont archivés dans <code>/var/log/archive/</code></p>
</li>
<li>
<p>Un rapport de maintenance est enregistré</p>
</li>
<li>
<p>Les administrateurs sont notifiés des anomalies persistantes</p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Use Case : <strong>System Monitoring</strong></p>
</li>
<li>
<p>Issue 35 : <strong>CI/CD Logging (GitHub Actions)</strong></p>
</li>
<li>
<p>Phase 10 : <strong>Finalisation &amp; Documentation</strong></p>
</li>
<li>
<p>Monolog configuré (log rotation, channels multiples)</p>
</li>
<li>
<p>Worker Messenger actif pour logs d’activité</p>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>Backend :</strong> Symfony 7 + Monolog + Filesystem</p>
</li>
<li>
<p><strong>Frontend :</strong> React (log viewer intégré à l’Admin Panel)</p>
</li>
<li>
<p><strong>Dossiers :</strong></p>
<ul>
<li>
<p><code>/var/log/halo.log</code> (principal)</p>
</li>
<li>
<p><code>/var/log/mistral.log</code> (analyse IA)</p>
</li>
<li>
<p><code>/var/log/mail.log</code> (Brevo)</p>
</li>
<li>
<p><code>/var/log/subscriptions.log</code> (Stripe)</p>
</li>
<li>
<p><code>/var/log/system.log</code> (infrastructure)</p>
</li>
</ul>
</li>
<li>
<p><strong>Rotation :</strong></p>
<ul>
<li>
<p>7 jours par défaut (<code>max_files: 7</code>)</p>
</li>
<li>
<p>Taille max : 5 Mo / fichier</p>
</li>
</ul>
</li>
<li>
<p><strong>Commandes CLI :</strong></p>
<pre><code class="language-bash">php bin/console halo:logs:cleanup
php bin/console halo:logs:archive
</code></pre>
</li>
</ul>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p>Centralisation dans un <strong>ELK Stack</strong> (Elasticsearch + Kibana)</p>
</li>
<li>
<p>Ajout d’un <strong>viewer interactif</strong> (filtrage live, couleurs)</p>
</li>
<li>
<p>Sauvegarde automatique sur <strong>S3 (Storage-System)</strong></p>
</li>
<li>
<p>Envoi automatique d’un rapport hebdomadaire d’incidents</p>
</li>
<li>
<p>Système d’alerte basé sur volume ou fréquence d’erreurs</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : Logs &amp; Maintenance</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>