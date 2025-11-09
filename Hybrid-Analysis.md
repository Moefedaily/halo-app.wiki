<h1>Use Case – Hybrid Analysis Engine</h1>
<h2>1. Objective</h2>
<p>Mettre en place le <strong>moteur d’analyse hybride HALO</strong>, combinant :</p>
<ul>
<li>
<p>une <strong>analyse locale</strong> (règles de détection basées sur mots-clés / regex), et</p>
</li>
<li>
<p>une <strong>analyse IA distante</strong> via <strong>Mistral API</strong>.</p>
</li>
</ul>
<p>L’objectif est d’optimiser la performance et la précision du système d’alerte :<br>
les contenus sont d’abord filtrés localement, puis enrichis d’un score IA lorsque nécessaire.</p>
<p>Ce moteur permet à HALO d’être <strong>scalable</strong>, <strong>résilient</strong> (fallback local si IA indisponible), et <strong>transparent</strong> (explicabilité des résultats).</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
HALO Engine | Orchestrateur du pipeline d’analyse
AIAnalysisService (Mistral) | Fournit les résultats IA distants
LocalRuleEngine | Exécute les détections de base (regex, listes noires)
ContentSyncService | Source des contenus à analyser
AlertService | Crée des alertes selon les scores finaux


<hr>
<h2>7. Linked Endpoints</h2>
<pre><code>POST   /api/analysis/run
GET    /api/analysis/results
POST   /api/analysis/manual/{contentId}
GET    /api/contents/{id}
GET    /api/alerts
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Les contenus sont analysés automatiquement à l’insertion</p>
</li>
<li>
<p>Le champ <code>analysis_status</code> passe de <code>pending</code> → <code>analyzed</code></p>
</li>
<li>
<p>Les scores locaux et IA sont stockés en base (<code>score_local</code>, <code>score_ai</code>, <code>final_score</code>)</p>
</li>
<li>
<p>Les alertes correspondantes sont générées avec leur niveau de gravité</p>
</li>
<li>
<p>Les parents reçoivent les notifications en temps réel via Mercure</p>
</li>
<li>
<p>Le backend maintient des logs complets des traitements IA</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p>Chaque contenu dispose d’un résultat d’analyse (<code>contents.score</code>)</p>
</li>
<li>
<p>Les alertes sont créées ou mises à jour selon le seuil défini</p>
</li>
<li>
<p>Les erreurs IA sont loggées sans bloquer le système</p>
</li>
<li>
<p>Le pipeline d’analyse reste non bloquant et asynchrone</p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Issue 32 : Worker Messenger opérationnel</p>
</li>
<li>
<p>Issue 30 : Intégration Mistral API</p>
</li>
<li>
<p>Issue 3 : Synchronisation de contenu prête</p>
</li>
<li>
<p>Phase 3 : Système d’alertes actif</p>
</li>
<li>
<p>Phase 6 : Notifications Mercure configurées</p>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>Architecture :</strong> Event-driven (Messenger + Asynchronous Jobs)</p>
</li>
<li>
<p><strong>Backend :</strong> Symfony + Doctrine ORM</p>
</li>
<li>
<p><strong>Composants :</strong></p>
<ul>
<li>
<p><code>AIAnalysisService</code> → Client Mistral API</p>
</li>
<li>
<p><code>LocalRuleEngine</code> → Regex / mot-clés / règles sensibles</p>
</li>
<li>
<p><code>HybridAnalysisEngine</code> → Fusion des résultats</p>
</li>
</ul>
</li>
<li>
<p><strong>Seuils :</strong></p>
<ul>
<li>
<p>Local: ≥ 0.5 → IA requise</p>
</li>
<li>
<p>Global: ≥ 0.7 → Alerte générée</p>
</li>
</ul>
</li>
<li>
<p><strong>Performance :</strong> Traitement batch ou individuel (CRON possible)</p>
</li>
<li>
<p><strong>Stockage :</strong> Logs dans <code>/var/log/mistral.log</code></p>
</li>
</ul>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p>Analyse d’images via Mistral multimodal</p>
</li>
<li>
<p>Pondération dynamique basée sur le comportement antérieur</p>
</li>
<li>
<p>Ajustement des seuils par parent</p>
</li>
<li>
<p>Tableau d’explicabilité IA (“Pourquoi cette alerte ?”)</p>
</li>
<li>
<p>Export des analyses pour audit éthique</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : Hybrid Analysis Engine</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>