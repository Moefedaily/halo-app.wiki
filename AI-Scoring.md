<h1>Use Case – AI Scoring &amp; Categorization</h1>
<h2>1. Objective</h2>
<p>Mettre en place le <strong>système de scoring et de catégorisation IA</strong> pour évaluer le niveau de risque des contenus analysés (textes, images, messages).<br>
Ce module attribue :</p>
<ul>
<li>
<p>un <strong>score numérique (0 à 1)</strong> représentant le degré de toxicité ou de danger,</p>
</li>
<li>
<p>une <strong>catégorie sémantique</strong> (violence, harcèlement, contenu inapproprié, etc.),</p>
</li>
<li>
<p>et un <strong>niveau de gravité</strong> (<code>low</code>, <code>medium</code>, <code>high</code>) exploité par le moteur d’alertes.</p>
</li>
</ul>
<p>L’objectif est de permettre aux parents et à l’IA d’interpréter les résultats de façon <strong>cohérente, traçable et exploitable</strong>.</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
HybridAnalysisEngine | Source des données brutes à scorer
AIAnalysisService (Mistral) | Fournit la prédiction et les labels IA
AlertService | Génère les alertes basées sur le score final
Parent / Dashboard | Visualise les résultats et les catégories détectées
ReportService | Intègre les scores dans les rapports PDF


<hr>
<h2>7. Linked Endpoints</h2>
<pre><code>POST   /api/analysis/run
GET    /api/analysis/results
GET    /api/contents/{id}
GET    /api/alerts
GET    /api/reports
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Chaque contenu analysé a un <strong>score AI + labels</strong></p>
</li>
<li>
<p>La <strong>gravité</strong> (<code>low</code>, <code>medium</code>, <code>high</code>) est calculée</p>
</li>
<li>
<p>Les <strong>alertes</strong> sont créées automatiquement si score &gt; 0.7</p>
</li>
<li>
<p>Les parents reçoivent les alertes via Mercure</p>
</li>
<li>
<p>Les rapports PDF incluent les tendances et catégories dominantes</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p><code>contents.score</code> et <code>contents.labels</code> mis à jour</p>
</li>
<li>
<p><code>alerts</code> créées pour les scores critiques</p>
</li>
<li>
<p>Les rapports hebdomadaires reflètent les catégories détectées</p>
</li>
<li>
<p>Les logs IA sont complets et traçables (<code>mistral.log</code>)</p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Use Case : <strong>Hybrid Analysis Engine</strong></p>
</li>
<li>
<p>Phase 9 : <strong>Intégration Mistral IA</strong></p>
</li>
<li>
<p>Issue 32 : <strong>Queue Messenger &amp; Workers</strong></p>
</li>
<li>
<p>Issue 33 : <strong>Frontend Visualisation IA</strong></p>
</li>
<li>
<p>Issue 15 : <strong>AlertService fonctionnel</strong></p>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>Backend :</strong> Symfony 7, services <code>AIAnalysisService</code> &amp; <code>HybridAnalysisEngine</code></p>
</li>
<li>
<p><strong>Frontend :</strong> React (graphiques via Recharts)</p>
</li>
<li>
<p><strong>Seuils de gravité :</strong></p>
<ul>
<li>
<p><code>0.0–0.4 → low</code></p>
</li>
<li>
<p><code>0.4–0.7 → medium</code></p>
</li>
<li>
<p><code>&gt; 0.7 → high</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Format JSON IA :</strong></p>
<pre><code class="language-json">{
  "score": 0.83,
  "labels": ["harassment", "violence", "insult"]
}
</code></pre>
</li>
<li>
<p><strong>Logging :</strong> <code>var/log/mistral.log</code></p>
</li>
<li>
<p><strong>Mise à jour en cascade :</strong></p>
<ul>
<li>
<p><code>contents.analysis_status = analyzed</code></p>
</li>
<li>
<p><code>alerts.severity = derived from score</code></p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p>Pondération dynamique selon l’âge du compte enfant</p>
</li>
<li>
<p>Apprentissage personnalisé (profil comportemental)</p>
</li>
<li>
<p>Ajout d’une <strong>IA explicative</strong> (“Pourquoi ce contenu est risqué ?”)</p>
</li>
<li>
<p>Comparaison des tendances IA entre périodes</p>
</li>
<li>
<p>Export CSV des scores IA pour analyse externe</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : AI Scoring &amp; Categorization</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>