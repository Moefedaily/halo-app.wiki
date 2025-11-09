<h1>Use Case – Release 1.0.0 – Publication du MVP HALO</h1>
<h2>1. Objective</h2>
<p>Préparer, valider et publier la <strong>version stable 1.0.0</strong> du projet <strong>HALO</strong>, correspondant au <strong>MVP complet</strong> (Minimum Viable Product) validé dans le cahier des charges.</p>
<p>Cette version représente le <strong>jalon final</strong> du développement initial : toutes les fonctionnalités principales sont intégrées, testées et documentées.<br>
L’objectif est de livrer une <strong>version stable, reproductible et démontrable</strong>, prête à être utilisée par les utilisateurs finaux et présentée lors de la soutenance.</p>
<hr>
<h2>2. Actors</h2>

Acteur | Description
-- | --
Développeur principal | Valide le code et prépare la release
CI/CD GitHub Actions | Vérifie la qualité du code avant packaging
CleverCloud | Environnement cible pour le déploiement
Admin / Product Owner | Vérifie les livrables et la conformité fonctionnelle
Public / Jury | Consulte la démo publique du MVP


<hr>
<h2>7. Linked Endpoints</h2>
<pre><code>GET    /api/system/status
GET    /api/version
GET    /api/system/health
</code></pre>
<hr>
<h2>8. Expected Output</h2>
<ul>
<li>
<p>Tag Git <code>v1.0.0</code> créé et visible sur GitHub</p>
</li>
<li>
<p>Documentation complète dans le wiki et le dépôt principal</p>
</li>
<li>
<p>Build backend et frontend déployés avec succès sur CleverCloud</p>
</li>
<li>
<p>Démo publique opérationnelle avec données cohérentes</p>
</li>
<li>
<p>CI/CD “verts” sur la release taguée</p>
</li>
<li>
<p>Archive <code>halo-v1.0.0.zip</code> générée automatiquement</p>
</li>
<li>
<p>Lien de démo partagé avec l’équipe et le jury</p>
</li>
</ul>
<hr>
<h2>9. Postconditions</h2>
<ul>
<li>
<p>La version stable 1.0.0 est <strong>en ligne</strong> et <strong>documentée</strong></p>
</li>
<li>
<p>Tous les tests (unitaires, intégration, e2e) passent avec succès</p>
</li>
<li>
<p>La documentation technique et fonctionnelle est figée</p>
</li>
<li>
<p>Le tag <code>v1.0.0</code> est archivé sur GitHub et disponible pour rollback</p>
</li>
<li>
<p>La version est annoncée officiellement (README, wiki, présentation)</p>
</li>
</ul>
<hr>
<h2>10. Dependencies</h2>
<ul>
<li>
<p>Use Case : <strong>GitHub Actions CI/CD</strong></p>
</li>
<li>
<p>Use Case : <strong>CleverCloud Deployment</strong></p>
</li>
<li>
<p>Phase 10 : <strong>Finalisation &amp; Documentation du projet HALO</strong></p>
</li>
<li>
<p>Documentation complète dans le wiki HALO :</p>
<ul>
<li>
<p>MLD</p>
</li>
<li>
<p>Maquettes Figma</p>
</li>
<li>
<p>API Endpoints</p>
</li>
<li>
<p>Architecture et Standards</p>
</li>
</ul>
</li>
<li>
<p>Issues 34 → 39 fermées</p>
</li>
</ul>
<hr>
<h2>11. Notes techniques</h2>
<ul>
<li>
<p><strong>Commandes principales :</strong></p>
<pre><code class="language-bash">git checkout main
git merge dev
git tag -a v1.0.0 -m "Release HALO 1.0.0 - MVP Final"
git push origin main --tags
clever deploy
</code></pre>
</li>
<li>
<p><strong>Fichiers modifiés :</strong></p>
<ul>
<li>
<p><code>VERSION</code> → <code>1.0.0</code></p>
</li>
<li>
<p><code>CHANGELOG.md</code></p>
</li>
<li>
<p><code>README.md</code> (ajout section “Release Notes”)</p>
</li>
<li>
<p><code>.env.prod</code> (vérification)</p>
</li>
</ul>
</li>
<li>
<p><strong>Archive finale :</strong></p>
<pre><code>halo-v1.0.0.zip
├── src/        (backend Symfony)
├── assets/     (frontend React)
├── docker/     
├── docs/
├── VERSION
└── README.md
</code></pre>
</li>
<li>
<p><strong>Badge release GitHub :</strong></p>
<pre><code>![Release](https://img.shields.io/github/v/release/halo-project/halo?label=Release)
</code></pre>
</li>
</ul>
<hr>
<h2>12. Future Extensions</h2>
<ul>
<li>
<p>Release <code>1.1.0</code> : ajout du mode “Staging”</p>
</li>
<li>
<p>Release <code>1.2.0</code> : IA multimodale (image + texte)</p>
</li>
<li>
<p>Version <code>2.0</code> : refonte UX + intégration d’un moteur IA local</p>
</li>
<li>
<p>Intégration automatique du <strong>CHANGELOG</strong> dans la page admin</p>
</li>
<li>
<p>Publication automatique des <strong>release notes</strong> sur le wiki</p>
</li>
</ul>
<hr>
<p><strong>Projet HALO – Cas d’utilisation : Release 1.0.0 – Publication du MVP HALO</strong><br>
Version : 1.0.0<br>
Mise à jour : Novembre 2025</p>