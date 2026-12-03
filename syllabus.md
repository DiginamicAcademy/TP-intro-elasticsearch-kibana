# Syllabus — TP — Introduction à Elasticsearch

## 1. Fiche signalétique

| Champ | Valeur |
| --- | --- |
| Intitulé | TP — Introduction à Elasticsearch |
| Titre RNCP | [RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/) — Expert en informatique et systèmes d'information |
| Bloc optionnel visé | Aucun bloc déclaré dans `config.yaml` |
| Durée | 1 jour — 7 h de formation effective |
| Langue | Français |
| Version du cours | v1.1.0 |

## 2. Public visé et prérequis

### Public visé

Apprenants engagés dans la préparation du titre professionnel RNCP40573 « Expert en informatique et systèmes d'information ». Le module ne vise aucun bloc optionnel déclaré : il s'adresse au public du titre, sans spécialisation de bloc.

### Prérequis

- Bases NoSQL orienté document : JSON, MongoDB.
- Docker Compose.
- Python 3 ; le client `elasticsearch` 9.5.1 requiert Python ≥ 3.10, et Python 3.12 est recommandé.
- Utilisation courante d'un terminal (PowerShell, Terminal macOS ou Linux).
- Un compte GitHub pour le dépôt de rendu.

## 3. Objectifs pédagogiques

À la fin du TP, l'apprenant sait :

1. Interroger l'API REST avec Kibana Dev Tools, Hoppscotch et curl ; expliquer index, document, shard, réplica et index inversé, et situer Elasticsearch par rapport à MongoDB.
2. Définir un mapping explicite et choisir entre `text` et `keyword`.
3. Écrire des requêtes Query DSL : `match`, `multi_match`, `bool`, `range`, `term`.
4. Observer l'effet d'un analyseur (`standard` vs `french`) avec l'API `_analyze`.
5. Ingérer en masse avec le client Python officiel (`helpers.bulk`).
6. Produire des agrégations (`terms`, `avg`, `range`, `date_histogram`).

## 4. Contribution au titre RNCP40573

Le module travaille les compétences suivantes du référentiel France Compétences.

**BC03 — Concevoir et développer une application informatique** (bloc obligatoire)

- Développer une application métier en appliquant des pratiques de sécurité

**BC04 — (Option) Manager la cybersécurité des systèmes, applications et bases de données** (bloc optionnel non déclaré)

- Identifier et alimenter des indicateurs d'activité pour soutenir le processus décisionnel

**BC05 — (Option) Construire et implémenter des modèles de big data et d'IA** (bloc optionnel non déclaré)

- Optimiser l'exploitation des données par l'extraction, la transformation et le chargement
- Concevoir une base de données pour les traitements analytiques

**BC06 — (Option) Concevoir et déployer des infrastructures DevOps automatisées** (bloc optionnel non déclaré)

- Orchestrer des environnements conteneurisés

Les blocs BC04, BC05 et BC06 sont optionnels et non déclarés dans `config.yaml` ; leurs compétences sont signalées à titre informatif, au-delà du périmètre déclaré.

## 5. Programme de la journée

7 h de formation effective, hors pauses et déjeuner.

| Horaire | Durée | Séquence | Contenu | Livrable |
| --- | --- | --- | --- | --- |
| 09:00–09:30 | 30 min | Mise en place — exercice 0 | Démarrage de la stack Docker Compose, vérification de la santé du cluster, accès à Kibana ; envoi de `GET /` avec Kibana Dev Tools, curl et, s'il est installé, Hoppscotch ; authentification et codes HTTP. | Cluster « green », Kibana accessible |
| 09:30–11:00 | 1 h 30 | Partie 1 — Concepts, CRUD et mapping | Index, document, shard, réplica, index inversé ; comparaison avec MongoDB ; opérations CRUD ; mapping dynamique et explicite ; types `text` et `keyword`, sous-champs ; création de l'index `offres` avec `dynamic: strict`, 1 shard et 0 réplica. | `requetes/partie1.txt` |
| 11:00–11:15 | 15 min | Pause | | |
| 11:15–12:30 | 1 h 15 | Partie 2 — Ingestion en Python | API `_bulk`, `helpers.bulk`, générateur de lecture ligne à ligne, identifiants stables et idempotence, option `--reset`, `refresh`, affichage des erreurs ; vérification dans Kibana avec une data view. | `ingest.py` |
| 12:30–13:30 | 1 h | Déjeuner | | |
| 13:30–15:00 | 1 h 30 | Partie 3 — Recherche et analyseurs | Analyseurs `standard` et `french` avec `_analyze` ; score BM25 ; contexte requête et contexte filtre ; requêtes `match`, `multi_match`, `term`, `range`, `geo_distance`, `bool` ; pagination et surlignage. | `requetes/partie3.txt` |
| 15:00–15:15 | 15 min | Pause | | |
| 15:15–16:15 | 1 h | Partie 4 — Agrégations | Agrégations de regroupement et métriques ; `terms`, `avg`, `range`, `date_histogram`, `stats` ; agrégations imbriquées et `size: 0` ; visualisation dans Kibana Lens (exercice facultatif). | `requetes/partie4.txt` |
| 16:15–17:30 | 1 h 15 | Mini-défi et restitution | `search.py` : requête `bool` avec filtres ville, contrat, télétravail, salaire et distance, pagination, extrait surligné et facettes ; restitution du dépôt et des réponses. | `search.py`, `REPONSES.md` |

## 6. Méthodes pédagogiques

- TP guidé en autonomie sur poste, à partir du kit fourni et de l'énoncé.
- Alternance de courtes notions clés et d'exercices d'application.
- Questions de réflexion consignées dans `REPONSES.md`.
- Commits réguliers dans un dépôt Git personnel, avec messages explicites.
- Accompagnement individuel du formateur et correction selon le barème.
- Restitution finale du dépôt et échange sur les résultats.

## 7. Moyens

- Un poste par apprenant : Docker avec 4 Go de RAM disponibles, ports 9200 et 5601 libres, Python ≥ 3.10 (3.12 recommandé), Git, un éditeur de texte et un navigateur.
- Le kit-TP : `docker-compose.yml`, `.env.example`, `data/generate_offres.py`, `es_client.py`, `ingest.py`, `search.py` et `requirements.txt`.
- Elasticsearch et Kibana 9.5.4, client Python `elasticsearch` 9.5.1, Docker Compose v2.
- Accès à Internet pour cloner le dépôt, installer les dépendances et consulter la documentation.
- Un dépôt GitHub personnel pour le rendu.
- Le support de TP et Kibana Dev Tools comme outil principal d'interrogation.

## 8. Modalités d'évaluation

L'évaluation est individuelle et porte sur le dépôt GitHub personnel rendu au formateur à la fin du TP. Le dépôt est public, ou privé avec le formateur ajouté comme collaborateur.

Contenu attendu : `requetes/partie1.txt`, `requetes/partie3.txt`, `requetes/partie4.txt`, `ingest.py`, `search.py` et `REPONSES.md`. Le fichier `.env` ne doit pas être versionné.

| Critère | Points |
| --- | --- |
| Partie 1 : requêtes et réponses (CRUD, mapping dynamique) | 3 |
| Mapping `offres` : types, sous-champs `brut` et `texte`, `dynamic: strict` | 3 |
| `ingest.py` : générateur, `_id` stable, `--reset`, erreurs affichées | 4 |
| Partie 3 : `match`/`term` expliqués, `bool` correcte, géo, surlignage | 4 |
| Partie 4 : agrégations imbriquées, `date_histogram`, `range` | 3 |
| `search.py` : filtres, facettes, pagination | 3 |
| Pénalité : secret versionné dans Git | −2 |
| **Total** | **20** |

## 9. Accessibilité

- Le support est rédigé en français et donne les commandes pour Windows (PowerShell), macOS et Linux.
- Le TP s'exécute intégralement sur le poste de l'apprenant ; les outils nécessaires sont listés dans les moyens.
- Les fichiers du kit imposent des fins de ligne LF et fournissent les réglages d'éditeur (EditorConfig, VS Code) pour éviter les écarts entre systèmes.

## 10. Ressources

- Dépôt du cours : <https://github.com/DiginamicAcademy/TP-intro-elasticsearch-kibana>
- Fiche France Compétences : <https://www.francecompetences.fr/recherche/rncp/40573/>
- Elastic — Install Elasticsearch with Docker Compose : <https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-docker-compose>
- Elasticsearch — releases GitHub : <https://github.com/elastic/elasticsearch/releases>
- Elasticsearch — release notes : <https://www.elastic.co/docs/release-notes/elasticsearch>
- Client Python `elasticsearch` sur PyPI : <https://pypi.org/project/elasticsearch/>
- Hoppscotch — documentation Interceptor : <https://docs.hoppscotch.io/documentation/features/interceptor>

## 11. Mise à jour

Document généré le 3 décembre 2026 à partir de la version v1.1.0 du cours, conformément à `config.yaml` et à la fiche France Compétences RNCP40573.
