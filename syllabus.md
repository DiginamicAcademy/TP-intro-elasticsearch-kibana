# Syllabus du module TP : Introduction à Elasticsearch

## 1. Fiche signalétique

| Champ | Valeur |
| --- | --- |
| Intitulé | TP : Introduction à Elasticsearch |
| Titre RNCP | Expert en informatique et systèmes d'information (RNCP40573), niveau 7, délivré par 3W ACADEMY |
| Bloc visé | Aucun bloc optionnel déclaré. Le module s'adresse au public du titre dans son ensemble. |
| Durée | 1 jour (7 h) |
| Langue | Français |
| Mode de déroulement | Mixte : présentiel, distanciel ou combinaison des deux |
| Encadrement | Formation animée par un formateur ou une formatrice, en présentiel ou à distance |
| Version du cours | v1.1.2 |

## 2. Public visé et prérequis

### Public visé

Apprenants engagés dans la préparation du titre professionnel RNCP40573 "Expert en informatique et systèmes d'information", niveau 7. Aucun bloc optionnel n'est déclaré pour ce module : le public est celui du titre, sans spécialisation de bloc.

### Prérequis

- Bases NoSQL orientées document : JSON et MongoDB.
- Docker Compose.
- Python 3, avec un environnement virtuel ; le client `elasticsearch` 9.5.1 requiert Python 3.10 ou plus récent, et Python 3.12 est recommandé.
- Utilisation courante d'un terminal (PowerShell, Terminal macOS ou Linux).
- Git et un compte GitHub pour le dépôt de rendu.

## 3. Objectifs pédagogiques

À la fin du TP, l'apprenant sait :

1. Interroger l'API REST avec Kibana Dev Tools, Hoppscotch et curl ; expliquer index, document, shard, réplica et index inversé, et situer Elasticsearch par rapport à MongoDB.
2. Définir un mapping explicite et choisir entre `text` et `keyword`.
3. Écrire des requêtes Query DSL : `match`, `multi_match`, `bool`, `range`, `term`.
4. Observer l'effet d'un analyseur (`standard` vs `french`) avec l'API `_analyze`.
5. Ingérer en masse avec le client Python officiel (`helpers.bulk`).
6. Produire des agrégations (`terms`, `avg`, `range`, `date_histogram`).

## 4. Contribution au titre RNCP40573

Le titre visé est le RNCP40573 "Expert en informatique et systèmes d'information", de niveau 7, délivré par 3W ACADEMY. Le module travaille les compétences suivantes du référentiel France Compétences.

**BC03 : Concevoir et développer une application informatique** (bloc commun)

- Développer une application métier en appliquant des pratiques de sécurité

**BC04 : (Option) Manager la cybersécurité des systèmes, applications et bases de données** (bloc optionnel non déclaré)

- Identifier et alimenter des indicateurs d'activité pour soutenir le processus décisionnel

**BC05 : (Option) Construire et implémenter des modèles de big data et d'IA** (bloc optionnel non déclaré)

- Optimiser l'exploitation des données par l'extraction, la transformation et le chargement
- Concevoir une base de données pour les traitements analytiques

**BC06 : (Option) Concevoir et déployer des infrastructures DevOps automatisées** (bloc optionnel non déclaré)

- Orchestrer des environnements conteneurisés

Aucun bloc optionnel n'est déclaré pour ce module. Les compétences des blocs BC04, BC05 et BC06 sont signalées à titre informatif : elles dépassent le périmètre déclaré, mais le TP les travaille effectivement.

## 5. Programme de la journée

La journée se déroule de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Les pauses figurent dans le tableau.

| Horaire | Durée | Séquence | Contenu | Livrable |
| --- | --- | --- | --- | --- |
| 9h00 à 9h30 | 30 min | Mise en place, exercice 0 | Démarrage de la stack Docker Compose, vérification de la santé du cluster et accès à Kibana ; envoi de `GET /` avec Kibana Dev Tools, curl et, s'il est installé, Hoppscotch ; authentification et codes HTTP. | Cluster "green", Kibana accessible |
| 9h30 à 11h00 | 1 h 30 | Partie 1 : Concepts, CRUD et mapping | Index, document, shard, réplica, index inversé ; comparaison avec MongoDB ; opérations CRUD ; mapping dynamique et explicite ; types `text` et `keyword`, sous-champs ; création de l'index `offres` avec `dynamic: strict`, 1 shard et 0 réplica. Exercices 1.1 à 1.4. | `requetes/partie1.txt` |
| 11h00 à 11h15 | 15 min | Pause | | |
| 11h15 à 12h30 | 1 h 15 | Partie 2 : Ingestion en Python | API `_bulk`, `helpers.bulk`, lecture ligne à ligne et production à la demande, identifiants stables et idempotence, option `--reset`, `refresh`, affichage des erreurs ; vérification dans Kibana avec une data view. Exercices 2.1 à 2.4. | `ingest.py` |
| 12h30 à 13h30 | 1 h | Déjeuner | | |
| 13h30 à 15h00 | 1 h 30 | Partie 3 : Recherche et analyseurs | Analyseurs `standard` et `french` avec `_analyze` ; score BM25 ; contexte requête et contexte filtre ; requêtes `match`, `multi_match`, `term`, `range`, `geo_distance`, `bool` ; pagination et surlignage. Exercices 3.1 à 3.6. | `requetes/partie3.txt` |
| 15h00 à 15h15 | 15 min | Pause | | |
| 15h15 à 16h00 | 45 min | Partie 4 : Agrégations | Agrégations de regroupement et métriques ; `terms`, `avg`, `range`, `date_histogram`, `stats` ; agrégations imbriquées et `size: 0` ; visualisation dans Kibana Lens (exercice facultatif). Exercices 4.1 à 4.5. | `requetes/partie4.txt` |
| 16h00 à 17h00 | 1 h | Mini-défi et restitution | `search.py` : requête `bool` avec filtres ville, contrat, télétravail, salaire et distance, pagination, extrait surligné et facettes ; restitution du dépôt et des réponses. | `search.py`, `REPONSES.md` |

## 6. Méthodes pédagogiques

- TP guidé, réalisé sur poste par chaque apprenant à partir du kit fourni et de l'énoncé.
- Alternance de courtes notions clés et d'exercices d'application.
- Questions de réflexion consignées dans `REPONSES.md`.
- Commits réguliers dans un dépôt Git personnel, avec des messages explicites.
- Accompagnement individuel du formateur ou de la formatrice, et correction selon le barème.
- Restitution finale du dépôt et échange sur les résultats.

La formation est animée par un formateur ou une formatrice. Selon le mode retenu, l'accompagnement se fait en présentiel ou à distance.

## 7. Moyens

- Un poste par apprenant : Docker avec 4 Go de RAM disponibles, ports 9200 et 5601 libres, Python 3.10 ou plus récent (3.12 recommandé), Git, un éditeur de texte et un navigateur.
- Le kit du TP : `docker-compose.yml`, `.env.example`, `data/generate_offres.py`, `es_client.py`, `ingest.py`, `search.py` et `requirements.txt`.
- Elasticsearch et Kibana 9.5.4, client Python `elasticsearch` 9.5.1, Docker Compose v2.
- Un accès à Internet pour cloner le dépôt, installer les dépendances et consulter la documentation.
- Un dépôt GitHub personnel pour le rendu.
- Le support de TP et Kibana Dev Tools comme outil principal d'interrogation.

La formation peut se dérouler en présentiel ou à distance. Dans les deux cas, chaque apprenant dispose du poste et des outils décrits ci-dessus. Un formateur ou une formatrice accompagne les apprenants : en présentiel, il ou elle est sur place ; à distance, il ou elle intervient à distance.

## 8. Modalités d'évaluation

L'évaluation est individuelle et porte sur le dépôt GitHub personnel rendu au formateur ou à la formatrice à la fin du TP. Le dépôt est public, ou privé avec accès accordé au formateur ou à la formatrice.

Contenu attendu : `requetes/partie1.txt`, `requetes/partie3.txt`, `requetes/partie4.txt`, `ingest.py`, `search.py` et `REPONSES.md`. Le fichier `.env` ne doit pas être versionné.

| Critère | Points |
| --- | --- |
| Partie 1 : requêtes et réponses (CRUD, mapping dynamique) | 3 |
| Mapping `offres` : types, sous-champs `brut` et `texte`, `dynamic: strict` | 3 |
| `ingest.py` : lecture ligne à ligne, `_id` stable, `--reset`, erreurs affichées | 4 |
| Partie 3 : `match` et `term` expliqués, `bool` correcte, géolocalisation, surlignage | 4 |
| Partie 4 : agrégations imbriquées, `date_histogram`, `range` | 3 |
| `search.py` : filtres, facettes, pagination | 3 |
| Pénalité : secret versionné dans Git | -2 |
| **Total** | **20** |

## 9. Accessibilité

- Le support est rédigé en français et donne les commandes pour Windows (PowerShell), macOS et Linux.
- Le TP s'exécute intégralement sur le poste de l'apprenant, en présentiel comme à distance ; les outils nécessaires sont décrits dans les moyens.
- Les fichiers du kit imposent des fins de ligne LF et fournissent les réglages d'éditeur (EditorConfig, VS Code) pour éviter les écarts entre systèmes.
- La formation peut se dérouler en présentiel ou à distance. L'accompagnement du formateur ou de la formatrice suit le mode retenu.

## 10. Ressources

### Chapitres du support

**Elasticsearch et Kibana en bref.** Présente le moteur de recherche distribué, l'interface Kibana et l'architecture de la stack du TP. Contribue à l'objectif 1 : l'apprenant situe Elasticsearch par rapport à MongoDB et explique index, document, shard et réplica.

**Glossaire.** Définit les termes du domaine, de l'index inversé au mapping en passant par l'analyseur et le score. Contribue à l'objectif 1 et soutient les objectifs 2 à 6 en fixant le vocabulaire commun.

**Outils pour envoyer les requêtes.** Décrit l'anatomie d'une requête HTTP, compare Kibana Dev Tools, Hoppscotch, curl et le client Python, et explique la configuration de Hoppscotch. Contribue à l'objectif 1 : interroger l'API REST avec plusieurs outils et interpréter les codes HTTP.

**Mise en place.** Décrit l'installation selon le système, la préparation du dépôt personnel, le démarrage de la stack Docker Compose, l'exercice 0 et le jeu de données de 5 000 offres. Contribue à l'objectif 1 par le premier appel `GET /` et prépare les objectifs 2 à 6 en fournissant un cluster opérationnel et un corpus commun.

**Partie 1 : Concepts, CRUD et mapping.** Couvre les opérations CRUD, le mapping dynamique et explicite, les types `text` et `keyword` et les sous-champs. Contribue aux objectifs 1 et 2 : l'apprenant manipule documents et index, puis définit un mapping explicite et choisit entre `text` et `keyword`.

**Partie 2 : Ingestion en Python.** Traite l'API `_bulk`, la lecture ligne à ligne, l'idempotence, l'option `--reset`, le refresh et l'affichage des erreurs. Contribue à l'objectif 5 : ingérer en masse avec `helpers.bulk`.

**Partie 3 : Recherche et analyseurs.** Explique les analyseurs `standard` et `french`, le score BM25, les contextes requête et filtre, puis les requêtes `match`, `multi_match`, `term`, `range`, `geo_distance` et `bool`, la pagination et le surlignage. Contribue aux objectifs 3 et 4.

**Partie 4 : Agrégations.** Présente les agrégations de regroupement et de métriques, les agrégations imbriquées et `size: 0`, avec `terms`, `avg`, `range`, `date_histogram` et `stats`. Contribue à l'objectif 6.

**Mini-défi, évaluation et sources.** Propose de compléter `search.py` en réutilisant les parties 3 et 4, décrit les livrables et le barème. Contribue aux objectifs 1 à 6 en les mobilisant dans une application de recherche complète.

### Références externes

- Dépôt du cours : https://github.com/DiginamicAcademy/TP-intro-elasticsearch-kibana
- Fiche France Compétences RNCP40573 : https://www.francecompetences.fr/recherche/rncp/40573/
- Elastic, installer Elasticsearch avec Docker Compose : https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-docker-compose
- Elasticsearch, versions publiées : https://github.com/elastic/elasticsearch/releases
- Elasticsearch, notes de version : https://www.elastic.co/docs/release-notes/elasticsearch
- Client Python `elasticsearch` sur PyPI : https://pypi.org/project/elasticsearch/
- Hoppscotch, documentation de l'intercepteur : https://docs.hoppscotch.io/documentation/features/interceptor

## 11. Mise à jour

- Date de dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.1.2.
- Référentiel RNCP40573 consulté le 7 décembre 2026 : https://www.francecompetences.fr/recherche/rncp/40573/.
