# Use Case – AI Analysis (Mistral Integration)

## 1. Objective

Mettre en place la **détection automatique de contenu sensible** dans HALO grâce à l’intégration du modèle **Mistral** (ou un mock temporaire).  
L’objectif est d’analyser les publications récupérées depuis les comptes connectés (Instagram, TikTok, etc.) et de leur attribuer un **score de risque**, une **catégorie**, et un **statut d’analyse**, afin d’alimenter le système d’alertes et de rapports.

Cette intégration constitue le cœur de la logique d’IA dans HALO.

---

## 2. Actors

| Acteur | Description |
|--------|--------------|
| **Système HALO** | Envoie le contenu à analyser et stocke les résultats |
| **Mistral API / Mock Service** | Analyse le texte et retourne le score + labels |
| **Parent** | Consulte les résultats d’analyse via le dashboard |
| **Enfant** | Source du contenu analysé |

---

## 3. Preconditions

- Les comptes sociaux sont connectés et synchronisés (`accounts`, `contents` existants).  
- Les contenus à analyser ont `analysis_status = pending`.  
- Le **token Mistral API** est configuré (ou mock activé).  
- Le **service d’analyse** (`ContentAnalysisService`) est prêt.  
- Le **score threshold** de déclenchement d’alerte est défini (ex: 0.75).  

---

## 4. Main Scenario (Nominal Flow)

| Étape | Processus | Réaction du système |
|-------|------------|---------------------|
| 1 | HALO identifie les contenus non analysés | `ContentRepository->findPending()` |
| 2 | Le service envoie le texte/média à Mistral | `POST /v1/chat/completions` (API ou mock) |
| 3 | Mistral renvoie une réponse structurée | Score + catégorie + message explicatif |
| 4 | HALO met à jour le contenu | `analysis_status = analyzed` + `score` + `labels` |
| 5 | Si score > seuil, une alerte est créée | `AlertService->create()` |
| 6 | Une notification est générée pour le parent | `NotificationService->createForParent()` |
| 7 | Le contenu est inclus dans le prochain rapport hebdomadaire | `ReportDataCollector` collecte les statistiques |

---

## 5. Alternative Flows

| Cas | Description | Comportement |
|------|--------------|--------------|
| API Mistral indisponible | Pas de réponse | Utiliser le mock interne ou retenter plus tard |
| Temps de réponse trop long | Timeout | Marquer le contenu `analysis_status = failed` |
| Données incomplètes | Pas de texte ou image | Ignorer le contenu et logguer l’erreur |
| Score incertain | Réponse ambiguë | Marquer `analysis_status = flagged` |
| Erreur JSON | Réponse mal formatée | Log + sauvegarde brute dans `labels_raw` |

---

## 6. Linked Entities

| Entité | Description |
|---------|--------------|
| `contents` | Texte, média, score et statut d’analyse |
| `alerts` | Alertes générées selon le score |
| `notifications` | Messages de prévention envoyés |
| `groups` | Contexte d’analyse |
| `users` | Parents liés aux contenus analysés |

---

## 7. Linked Endpoints

```

POST   /api/analysis/run
GET    /api/contents?status=pending
GET    /api/contents/{id}

````

---

## 8. Expected Output

- Le système génère pour chaque contenu :
  - `score` de risque entre 0.0 et 1.0  
  - `labels` : catégories identifiées (violence, harcèlement, langage inapproprié, etc.)  
  - `message` explicatif synthétisé (ex: “Contenu jugé toxique à 82 %”)  
  - `analysis_status` mis à jour (`analyzed` ou `flagged`)  
- Si score > seuil :
  - Création d’une alerte et notification immédiate.  
- Tous les résultats sont visibles dans :
  - `/api/contents`
  - Dashboard React (table des analyses)
  - Rapport hebdomadaire PDF

---

## 9. Postconditions

- Le champ `analysis_status` de chaque contenu est mis à jour.  
- Le score et les labels sont enregistrés en base (`contents.score`, `contents.labels`).  
- Les alertes sont créées si nécessaire.  
- Les notifications parent sont générées (temps réel via Mercure).  
- Les logs d’analyse contiennent les entrées traitées et les erreurs éventuelles.  

---

## 10. Dependencies

- Phase 3 – Synchronisation de contenu (AccountSyncService)  
- Phase 7 – Notifications et Alertes (Mercure Hub)  
- Phase 9 – IA Mistral intégrée ou mockée  
- Issue 22 – ContentAnalysisService + AlertService  

---

## 11. Notes techniques

- **Backend :** Symfony 7  
- **Service :** `ContentAnalysisService`  
- **Librairie HTTP :** `symfony/http-client`  
- **API :** `https://api.mistral.ai/v1/chat/completions`  
- **Modèle recommandé :** `mistral-medium` ou `mistral-tiny` (MVP)  
- **Mode mock :** JSON statique simulant une réponse AI  
- **Threshold :** configurable (`AI_SCORE_THRESHOLD=0.75`)  
- **Stockage :** Résultats stockés dans `contents.labels (JSON)`  
- **Journalisation :** `var/log/analysis.log`  

---

## 12. Example Response (Mistral)

```json
{
  "score": 0.84,
  "labels": ["harassment", "violence"],
  "message": "This content contains aggressive and offensive language."
}
````

---

## 13. Future Extensions

* Ajout d’analyse d’images (OCR + vision API)
* Fine-tuning du modèle Mistral pour contenus jeunesse
* Prise en compte du contexte (conversations, historique)
* Enrichissement des rapports IA (métriques globales)
* Optimisation via workers (analyse asynchrone en lot)

---

Projet HALO – Cas d’utilisation : AI Analysis (Mistral Integration)
Version : 1.0.0
Mise à jour : Novembre 2025