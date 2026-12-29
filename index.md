# Portfolio Data Engineer - Sébastien ULESIE

Ici les projets réalisés dans le cadre du [parcours de formation en ingénierie des données d'Openclassrooms](https://openclassrooms.edu/fr/paths/1039-data-engineer) ([RNCP 39775](https://www.francecompetences.fr/recherche/rncp/39775/)). Les travaux couvrent l’analyse, la modélisation, l’ingestion, la transformation, la qualité, l’orchestration, la mise à disposition des données et la gestion de projet.

## Sommaire

1. [Vue d’ensemble des projets](#vue-densemble-des-projets)
2. [Projet 2 : Analyse exploratoire des données éducatives](#projet-2-analyse-exploratoire-des-données-éducatives)
3. [Projet 3 : Analyse base de données SQL de données immobilières](#projet-3-analyse-base-de-données-sql-de-données-immobilières)
4. [Projet 4 : Auditer un environnement de données](#projet-4-auditer-un-environnement-de-données)
5. [Projet 5 : Migration de données de santé vers MongoDB](#projet-5-migration-de-données-de-santé-vers-mongodb)
6. [Projet 6 : Anticiper les besoins en consommation de bâtiments](#projet-6-anticiper-les-besoins-en-consommation-de-bâtiments)
7. [Projet 7 : Concevoir et analyser une base de données NoSQL](#projet-7-concevoir-et-analyser-une-base-de-données-nosql)
8. [Projet 8 : Construire et tester une infrastructure de données](#projet-8-construire-et-tester-une-infrastructure-de-données)
9. [Projet 9 : Gérer des tickets clients avec Redpanda et PySpark](#projet-9-gérer-des-tickets-clients-avec-redpanda-et-pyspark)
10. [Projet 10 : Construire et tester une automatisation de transformation et analyse de données](#projet-10-construire-et-tester-une-automatisation-de-transformation-et-analyse-de-données)
11. [Projet 11 : Développer un assistant pour la recommandation d'évènements culturels](#projet-11-développer-un-assistant-pour-la-recommandation-dévènements-culturels)
12. [Projet 12 : Créer et automatiser une architecture de données](#projet-12-créer-et-automatiser-une-architecture-de-données)
13. [Projet 13 : Passer un système IA du POC au MVP ](#projet-13-passer-un-système-ia-du-poc-au-mvp)
14. [Compétences transversales](#compétences-transversales)
15. [Valeur ajoutée](#valeur-ajoutée)
16. [Vue d’ensemble des technologies](#vue-densemble-des-technologies)
17. [Conclusion](#conclusion)

## Vue d’ensemble des projets

| Projet | Sujet | Technologies principales | Dépôt |
|--|--|--|--|
| Projet 2 | Analyse exploratoire des données éducatives et classement de pays | Python, pandas, SciPy, Plotly | [ICI](https://github.com/Sebules/Project_2_OpenClassrooms_Data_Engineer) |
| Projet 3 | Base relationnelle immobilière et analyses territoriales | PostgreSQL, SQL, Python, PostGIS, Folium | [ICI](https://github.com/Sebules/Project_3_OpenClassrooms_Data_Engineer) |
| Projet 4 | Audit d’un cube OLAP et analyse d’écarts de chiffre d’affaires | SQL Server, Azure Analysis Services, PostgreSQL, SQL, Power BI | [ICI](https://github.com/Sebules/Project_4_OpenClassrooms_Data_Engineer) |
| Projet 5 | Nettoyage et migration d’un jeu de données santé vers MongoDB | Python, pandas, MongoDB, pytest, Docker | [ICI](https://github.com/Sebules/Project_5_OpenClassrooms_Data_Engineer) |
| Projet 6 | Prédiction de consommation énergétique et d’émissions de bâtiments | Python, scikit-learn, BentoML, Pydantic, Docker | [ICI](https://github.com/Sebules/Project_6_OpenClassrooms_Data_Engineer) |
| Projet 7 | Analyse et distribution de données de locations Paris et Lyon | MongoDB, PyMongo, Polars, Docker, Power BI | [ICI](https://github.com/Sebules/Project_7_OpenClassrooms_Data_Engineer) |
| Projet 8 | Ingestion et transformation de données météorologiques | Airbyte, PostgreSQL, dbt, AWS, Docker | [ICI](https://github.com/Sebules/Project_8_OpenClassrooms_Data_Engineer) |
| Projet 9 | Traitement temps réel de tickets clients | Redpanda, PySpark, Kafka, Parquet, Docker | [ICI](https://github.com/Sebules/Project_9_OpenClassrooms_Data_Engineer) |
| Projet 10 | Automatisation ETL et analyse des ventes de vin | Python, DuckDB, SQL, pytest, Kestra | [ICI](https://github.com/Sebules/Project_10_OpenClassrooms_Data_Engineer) |
| Projet 11 | Recherche augmentée (RAG) pour les événements culturels parisiens | LangChain, FAISS, Streamlit, LLM, Python | [ICI](https://github.com/Sebules/Project_11_OpenClassrooms_Data_Engineer.git) |
| Projet 12 | Pipeline RH et activités sportives | Redpanda, PostgreSQL, dbt, Kestra, Soda, Power BI | [ICI](https://github.com/Sebules/Project_12_OpenClassrooms_Data_Engineer) |
| Projet 13 | Projet de passage d'un système IA du POC au MVP déployable dans le cloud | Projet Agile, services AWS, estimation de coût | [ICI](https://github.com/Sebules/Project_13_OpenClassrooms_Data_Engineer) |


## Projet 2 Analyse exploratoire des données éducatives

### Contexte et objectif

L’analyse exploratoire des données EdStats de la Banque mondiale vise à proposer une première sélection de pays pour l’expansion internationale d’une entreprise EdTech. Le public étudié correspond aux niveaux lycée et enseignement supérieur.

### Réalisations

- Exploration et nettoyage de cinq fichiers EdStats, harmonisation des codes et filtrage des agrégats régionaux.
- Réduction du périmètre selon les besoins métier, la couverture des données et les corrélations entre indicateurs.
- Sélection de six indicateurs, comparaison des niveaux et des évolutions, puis création de classements et de visualisations.

### Architecture et fonctionnement

Les fichiers pays, séries, notes et valeurs sont inspectés puis rapprochés pour filtrer les thèmes éducatifs. Les indicateurs sélectionnés alimentent les analyses descriptives, les classements et les cartes choroplèthes.

### Outils et technologies

Python 3, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn, SciPy, Plotly, GeoPandas et Chart Studio.

### Résultats obtenus

| Démonstration | Résultat source |
|--|--|
| Taille de la table centrale EdStatsData | Environ 887 000 lignes |
| Pays retenus après le filtrage | 131 |
| Agrégats régionaux retirés | 26 |
| Indicateurs finaux | 6 |
| Population ayant terminé le secondaire, moyenne 1970 à 2010 | 8,8 % à 28,3 % |
| Scolarisation brute dans le supérieur, moyenne 1970 à 2010 | 6,8 % à 43,5 % |
| Pays en tête du score combiné | Australie, puis Canada, République tchèque, Finlande, Ukraine et Corée du Sud |

Les distributions sont décrites comme asymétriques à droite. Après des tests de normalité de Shapiro-Wilk, la corrélation de Spearman est utilisée. Une restriction aux pays à état civil complet ferait passer l’échantillon de 131 à 67 pays.

### Compétences démontrées

Exploration de jeux de données tabulaires volumineux, nettoyage, enrichissement, filtrage métier, analyse de couverture, tests statistiques, sélection d’indicateurs, classement et visualisation géographique.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_2_OpenClassrooms_Data_Engineer)

## Projet 3 Analyse base de données SQL de données immobilières

### Contexte et objectif

Ce POC immobilier réalisé pour Laplace Immo organise les mutations immobilières et les référentiels territoriaux afin d’étudier les prix au mètre carré, de comparer des territoires et de répondre à des questions métier. L’analyse porte principalement sur le premier semestre 2020.

### Réalisations

- Sélection et préparation de champs issus de trois classeurs, avec retrait des colonnes entièrement vides et données personnelles non conservées dans le modèle décrit.
- Conception d’un modèle relationnel normalisé et chargement dans PostgreSQL.
- Réalisation de 12 analyses SQL et production de cartes exploratoires.

### Architecture et fonctionnement

Les données alimentent huit tables : `region`, `departement`, `commune`, `geolocalisation`, `population`, `bien`, `vente` et `bien_vente`. Les clés primaires et étrangères relient les niveaux territoriaux, les biens, les ventes, la population et les coordonnées. PostGIS crée les géométries utilisées par Folium pour les cartes.

### Outils et technologies

Python, Jupyter, pandas, NumPy, GeoPandas, SQLAlchemy, PostgreSQL, SQL, SQL Power Architect, PostGIS, Folium et Branca.

### Résultats obtenus

| Indicateur documenté | Résultat |
|--|--|
| Tables chargées | 19 régions, 109 départements, 3 125 communes |
| Lignes de ventes et biens chargées | 34 169 pour chaque table |
| Appartements vendus de janvier à juin 2020 | 31 378 |
| Ventes d’appartements au T1 et au T2 | 16 776 et 17 393 |
| Prix moyen au mètre carré des appartements de 2 pièces | 4 870,06 €/m² |
| Prix moyen au mètre carré des appartements de 3 pièces | 4 243,71 €/m² |
| Requête de prix moyen départemental | Paris : 12 052,82 €/m² ; Hauts-de-Seine : 7 219,39 €/m² ; Val-de-Marne : 5 343,28 €/m² |

Extrait représentatif de la requête de prix moyen : `AVG(valeur / surface_carrez)`. 

### Compétences démontrées

Modélisation relationnelle, intégrité référentielle, préparation et chargement, SQL avec jointures et agrégations, analyses territoriales et représentation cartographique.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_3_OpenClassrooms_Data_Engineer)

## Projet 4 Auditer un environnement de données

### Contexte et objectif

L’audit porte sur un écart d’historique de chiffre d’affaires dans l’environnement décisionnel d’une chaîne de supermarchés. Il reconstitue un dictionnaire et un schéma de données, vérifie les chiffres dans un POC PostgreSQL et analyse les logs applicatifs.

### Réalisations

- Reconstruction d’un schéma en étoile composé d’une table de faits et de quatre dimensions.
- Chargement d’un extrait OLAP dans PostgreSQL et écriture de requêtes de contrôle des indicateurs.
- Reconstruction de quatre tables spécialisées de logs et simulation de leur alimentation par fonctions trigger PostgreSQL.

### Architecture et fonctionnement

L’environnement audité relie une base opérationnelle SQL Server, un cube Microsoft Azure Analysis Services et Power BI. Le prototype PostgreSQL rapproche ventes, produits, clients, calendrier et employés. Les logs des ventes indiquent des insertions le lendemain de la date commerciale observée.

### Outils et technologies

SQL Server, Azure Analysis Services, Power BI, PostgreSQL, SQL, SQL Power Architect, Python, pandas, SQLAlchemy et Jupyter Notebook.

### Résultats obtenus

| Vérification | Résultat consigné |
|--|--|
| Chiffre d’affaires du 14 août 2024 | 284 243,88 € |
| Premier montant observé | 275 186,59 € |
| Écart entre les deux montants | 9 057,29 € |
| Analyse des logs | Des ventes du 14 août sont insérées le 15 août 2024 |
| Autre requête de démonstration | Top 10 clients par chiffre d’affaires, par jointure ventes et produits |

Le rapprochement des dates de vente et d’insertion dans les logs fournit une piste cohérente avec un retard d’intégration ou de synchronisation.

### Compétences démontrées

Audit de données, schéma en étoile, dictionnaire de données, prototypage SQL, reconstitution de logs, analyse d’écart, documentation et recommandations de contrôle.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_4_OpenClassrooms_Data_Engineer)

## Projet 5 Migration de données de santé vers MongoDB

### Contexte et objectif

Le projet automatise le transfert d’un fichier CSV de données de santé vers une base MongoDB, avec contrôles de qualité, isolement des enregistrements incohérents et possibilité d’exporter les données.

### Réalisations

- Nettoyage générique et métier, conversion de types et contrôles de cohérence des âges, montants et dates.
- Migration des données par script Python, vérification du nombre de documents et création d’index.
- Scripts d’export CSV, fonctions CRUD, tests pytest et environnement Docker composé de services séparés.
- Configuration documentée de rôles MongoDB selon le principe du moindre privilège.

### Architecture et fonctionnement

Le CSV est lu et nettoyé avec pandas. Les documents sont chargés dans la collection MongoDB `healthcare_data` de la base `datasolutech`. Les données signalées comme invalides sont isolées dans des collections dédiées. Les services Docker organisent MongoDB, les tests, la migration et l’export.

### Outils et technologies

Python, pandas, MongoDB, PyMongo, pytest, Docker, Docker Compose et Jupyter Notebook.

### Résultats obtenus

Des tests d’intégrité du CSV, un test d’intégration qui compare le nombre de documents insérés au nombre de lignes du CSV nettoyé, des tests CRUD et des tests d’export. Les index portent sur `name`, `hospital`, `medical_condition`, `discharge_date` et `date_of_admission`. Extrait de contrôle post-migration : comparaison du nombre de documents dans MongoDB avec le nombre de lignes nettoyées avant insertion.

### Compétences démontrées

Migration de données, nettoyage, validation de types et de règles métier, conception d’index, opérations CRUD, tests automatisés, conteneurisation et gestion des accès.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_5_OpenClassrooms_Data_Engineer)

## Projet 6 Anticiper les besoins en consommation de bâtiments

### Contexte et objectif

Le projet vise à estimer la consommation d’énergie et les émissions de CO₂ de bâtiments non résidentiels à partir de leurs caractéristiques, dans le contexte de l’objectif de neutralité carbone de Seattle à l’horizon 2050. Une API permet de soumettre les attributs d’un bâtiment et de recevoir des prédictions.

### Réalisations

- Nettoyage des données, traitement des valeurs manquantes et des valeurs atypiques selon la méthode IQR.
- Comparaison de modèles supervisés en validation croisée sur les métriques R² et MAE.
- Sélection d’un modèle par cible et analyse des variables importantes.
- Exposition des modèles dans une API BentoML, validation des entrées avec Pydantic et conteneurisation Docker.

### Architecture et fonctionnement

Les notebooks préparent et entraînent deux modèles, sauvegardés dans des fichiers Joblib. Le service BentoML charge les modèles de consommation et d’émissions, valide les champs d’entrée puis renvoie les deux prédictions. Le service peut être lancé localement ou dans un conteneur Docker.

### Outils et technologies

Python 3.12, scikit-learn, pandas, NumPy, BentoML, Pydantic, Docker et AWS ECR.

### Résultats obtenus

| Démonstration | Élément documenté |
|--|--|
| Cibles prédites | Consommation totale en kBtu et émissions totales en tonnes métriques de CO₂ |
| Modèles comparés | `RandomForestRegressor`, `GradientBoostingRegressor` et `SVR` |
| Modèle retenu pour les émissions | `RandomForestRegressor`, meilleure MAE moyenne et R² équivalent au Gradient Boosting |
| Modèle retenu pour la consommation | `RandomForestRegressor` |
| Variables influentes sur les émissions | `NaturalGasUse` et `PropertyGFATotal` |
| Port local de l’API | 3000 |


### Compétences démontrées

Préparation de données, validation croisée, comparaison et sélection de modèles, interprétation de variables, conception d’API de prédiction, validation de schéma et déploiement conteneurisé.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_6_OpenClassrooms_Data_Engineer)

## Projet 7 Concevoir et analyser une base de données NoSQL

### Contexte et objectif

Pour l’association NosCités, le projet restaure et analyse des annonces de locations de Paris, ajoute celles de Lyon et étudie leur mise à disposition dans une architecture MongoDB distribuée et résiliente.

### Réalisations

- Import des annonces dans MongoDB et analyses par agrégation MongoDB et Polars.
- Connexion de MongoDB à Power BI au moyen de Python.
- Ajout d’un champ `property_city`, export de la collection combinée en JSON et conception d’un cluster shardé avec des zones par ville.

### Architecture et fonctionnement

Les données des deux villes sont regroupées dans une collection MongoDB. La documentation distingue un ReplicaSet Paris et un ReplicaSet Lyon, chacun avec trois membres de données et un arbitre, ainsi qu’un ReplicaSet de configuration. `mongos` sert de routeur et `property_city` de clé de partitionnement.

### Outils et technologies

Python, pandas, NumPy, Polars, MongoDB, PyMongo, MongoDB Compass, Docker et Power BI.

### Résultats obtenus

| Mesure | Résultat documenté |
|--|--|
| Annonces de Paris | 95 885 |
| Annonces de Lyon | 9 973 |
| Annonces combinées | 105 858 |
| Annonces avec disponibilité | 90 173 |
| Hôtes distincts | 71 979 |
| Réservations instantanées | 22 094, soit 23,04 % |
| Quartier parisien avec le plus d’annonces | Buttes-Montmartre, 10 555 |
| Médiane de nombre d’avis | 3,0 |

Exemple d’analyse par catégorie : logement entier, 85 733 annonces ; chambre privée, 8 975 ; chambre d’hôtel, 776 ; chambre partagée, 401.

### Compétences démontrées

Modélisation documentaire, import et export JSON, requêtes d’agrégation, analyse descriptive, intégration BI, réplication et partitionnement de données.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_7_OpenClassrooms_Data_Engineer)

## Projet 8 Construire et tester une infrastructure de données

### Contexte et objectif

Le pipeline ELT du projet Forecast 2.0 intègre des observations de stations météorologiques officielles et semi-professionnelles afin de fournir à l’équipe Data Science une base unifiée et contrôlée pour ses analyses et prévisions de demande électrique.

### Réalisations

- Ingestion par Airbyte de fichiers hétérogènes CSV, JSON et Excel dans un schéma PostgreSQL `raw`.
- Transformations dbt organisées en staging, intermediate et marts, avec harmonisation des unités et métadonnées de stations.
- Tests de qualité, documentation avec graphe de lignage et déploiement cloud décrit sur AWS.

### Architecture et fonctionnement

Airbyte, hébergé sur EC2, charge PostgreSQL sur Amazon RDS. dbt transforme les tables brutes en modèles d’analyse. Une tâche ECS Fargate, construite depuis une image ECR et déclenchée par EventBridge Scheduler, exécute `dbt build`. CloudWatch assure les journaux et la supervision documentés.

### Outils et technologies

Airbyte (`abctl`), PostgreSQL, dbt Core, Docker, Amazon RDS, EC2, ECS Fargate, ECR, EventBridge Scheduler, Secrets Manager, IAM, CloudWatch et SageMaker comme exemple de consommateur.

### Résultats obtenus

| Vérification ou caractéristique | Résultat documenté |
|--|--|
| Dernière exécution dbt indiquée | 26 tests exécutés, 0 échec |
| Synchronisation Airbyte | Peut dépasser 6 minutes |
| Planification du pipeline complet | Une exécution quotidienne à 7 h, fuseau Europe/Berlin |
| Modèle de faits | `fact_weather_observations`, clé composée station et horodatage |
| Modèle de dimension | `dim_weather_stations`, identifiant `station_id` |

Les tests comprennent `not_null`, `unique`, `relationships`, des valeurs acceptées pour le type de station et des contrôles de pluie, température, humidité et vent.

### Compétences démontrées

Ingestion multi-format, modélisation analytique, transformations ELT, tests, documentation et lignage, conteneurisation, services cloud et planification.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_8_OpenClassrooms_Data_Engineer)

## Projet 9 Gérer des tickets clients avec Redpanda et PySpark

### Contexte et objectif

Ce POC réalisé pour InduTech, une entreprise venant de migrer vers AWS et Redpanda, met en place un flux de tickets clients générés, validés, enrichis, agrégés par équipe et exportés pour analyse. 

### Réalisations

- Génération de tickets JSON et publication dans un topic Redpanda.
- Traitement en streaming avec PySpark pour valider et enrichir les demandes, priorités et équipes affectées.
- Agrégation en continu par équipe et export des tickets validés en Parquet avec métadonnées Kafka et checkpoints.
- Conteneurisation d’un cluster Redpanda à trois brokers et de quatre services applicatifs.

### Architecture et fonctionnement

Le producteur écrit dans `client_tickets`. Le lecteur PySpark valide et enrichit les messages, puis publie dans `tickets-validity`. Deux traitements consomment ce topic : agrégation vers `tickets-par-equipe` et export Parquet. Les fichiers peuvent ensuite être lus avec pandas.

### Outils et technologies

Redpanda, API Kafka, `confluent-kafka`, PySpark Structured Streaming, Python 3.12, Parquet, pandas, Docker et Docker Compose.

### Résultats obtenus

Exemple de sortie de l’agrégation par équipe :

```json
{"equipe":"Equipe SAV","nombre_tickets":4}
{"equipe":"Equipe Support","nombre_tickets":4}
{"equipe":"Equipe Development","nombre_tickets":2}
```

Les règles d’enrichissement attribuent `Yes` ou `No` à `validTicket`, les codes `R`, `I` ou `S` aux types de demande, et un niveau d’urgence de 1 à 3 selon la priorité.

### Compétences démontrées

Production et consommation d’événements, parsing JSON, validation de schéma, transformations streaming, agrégation, checkpoints, stockage Parquet et déploiement conteneurisé.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_9_OpenClassrooms_Data_Engineer)

## Projet 10 Construire et tester une automatisation de transformation et analyse de données

### Contexte et objectif

BottleNeck est un marchand de vin qui souhaite automatiser chaque mois le nettoyage, la réconciliation et l’analyse de données provenant de son CMS et de son ERP. Les livrables attendus sont des chiffres d’affaires et des extractions de vins premium et ordinaires.

### Réalisations

- Chargement de trois fichiers sources dans DuckDB et nettoyage générique et métier.
- Jointure ERP et Web via une table de liaison, avec contrôle du nombre de lignes avant et après jointure.
- Calcul du chiffre d’affaires global et par produit, classification par z-score, exports Excel et CSV.
- Orchestration Kestra avec tests pytest, boucle de retest documentée et exports finaux parallélisés.

### Architecture et fonctionnement

Les données ERP, Web et de liaison sont importées dans DuckDB. Les étapes de nettoyage, les contrôles de qualité, la fusion et les calculs alimentent un classeur Excel à deux feuilles et deux fichiers CSV. Kestra orchestre les scripts Python et les tests.

### Outils et technologies

Python, DuckDB, SQL, pandas, openpyxl, pytest, Kestra, Docker et Jupyter Notebook. Power BI est utilisé pour visualiser les tables et un tableau de bord.

### Résultats obtenus

| Démonstration | Résultat ou contrôle documenté |
|--|--|
| Rapport de chiffre d’affaires | Classeur Excel avec les feuilles `CA_products` et `CA_global` |
| Extractions par catégorie | `vins_premium.csv` et `vins_ordinaires.csv` |
| Contrôle de calcul | Somme des chiffres d’affaires par produit comparée au chiffre d’affaires global |
| Contrôle de jointure | Nombre de lignes comparé avant et après fusion ERP et Web |
| Contrôle de classification | Vérification des catégories premium ou ordinaire par rapport au z-score |



### Compétences démontrées

Automatisation ETL, nettoyage générique et métier, contrôle de jointure, calculs analytiques, classification statistique, tests de qualité et orchestration de flux.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_10_OpenClassrooms_Data_Engineer)

## Projet 11 Développer un assistant pour la recommandation d'évènements culturels

### Contexte et objectif

Ce POC teste un assistant conversationnel qui recherche des événements culturels à Paris dans des données OpenAgenda et répond en langage naturel en s’appuyant sur les seuls éléments récupérés.

### Réalisations

- Extraction et nettoyage des événements, contrôle géographique, suppression des doublons et traitement des descriptions.
- Construction de textes combinés, découpage en segments, génération d’embeddings et création d’un index FAISS.
- Développement d’une interface Streamlit avec génération par Ollama ou via l’API Mammouth et affichage cartographique d’événements géolocalisés.

### Architecture et fonctionnement

Les événements issus d’Opendatasoft sont contrôlés puis sauvegardés en CSV. Les textes sont découpés, vectorisés avec `BAAI/bge-m3` et indexés dans FAISS. Le retriever fournit le contexte au modèle de langage, puis Streamlit affiche la réponse. Le prompt demande de s’en tenir au contexte et de ne pas inventer de détails.

### Outils et technologies

Python, pandas, Shapely, Folium, LangChain, Sentence Transformers, `BAAI/bge-m3`, FAISS, Streamlit, LLM.

### Résultats obtenus

| Démonstration | Résultat documenté |
|:-|:-|
| Événements extraits et conservés après nettoyage | 11 679 puis 11 576 |
| Taille des segments et chevauchement | 500 caractères et 50 caractères |
| Segments récupérés au plus | 3 |
| Seuil de similarité configuré | 0,5 |
| Échantillon de développement | 100 lignes au maximum lorsque `MODE_DEV` est activé |
| Modèle d’embedding | `BAAI/bge-m3` |

Le jeu conservé est limité aux événements parisiens. Les tests documentés vérifient la fraîcheur des dates, l’appartenance géographique, les descriptions non nulles et l’unicité des identifiants `uid`.

### Compétences démontrées

Collecte de données ouvertes, validation géographique, nettoyage textuel, embeddings, recherche vectorielle, conception de pipeline RAG, tests de données et interface de restitution.

Dépôt GitHub : https://github.com/Sebules/Project_11_OpenClassrooms_Data_Engineer.git

## Projet 12 Créer et automatiser une architecture de données

### Contexte et objectif

Il s'agit de créer pour l'entreprise Sport Data Solution un POC de pipeline RH et sportif destiné à étudier des avantages liés à l’activité physique des salariés et leur impact financier. Les activités Strava sont simulées dans le périmètre décrit.

### Réalisations

- Ingestion de données RH et sportives, enrichissement des trajets et publication d’activités simulées dans Redpanda.
- Consommation des événements pour les stocker dans PostgreSQL et déclencher des notifications selon la correspondance entre sport déclaré et activité.
- Transformation dbt en modèles de restitution, contrôles Soda Core et dbt, orchestration Kestra et rapports Power BI différenciés selon les droits.

### Architecture et fonctionnement

Les fichiers RH alimentent PostgreSQL en schéma `raw` via Kestra. Un producteur Python publie les activités simulées vers Redpanda. Des consommateurs écrivent les événements en base ou préparent des notifications Slack. dbt transforme les données vers le schéma `analytics`, puis Soda vérifie la qualité. Power BI présente les indicateurs ; Prometheus et Grafana permettent de suivre les métriques Kestra.

### Outils et technologies

Docker, Redpanda, PostgreSQL, Python, Kestra, dbt Core, Soda Core, LLM, Slack, Google Maps Routes API, Prometheus, Grafana et Power BI.

### Résultats obtenus

| Démonstration | Règle ou valeur documentée |
|--|--|
| Historique d’activités synthétiques initial | 10 000 activités sur 365 jours |
| Génération simulée continue | 100 activités par jour |
| Avantage transport envisagé | 5 % du salaire annuel brut |
| Seuil de trajet par marche ou course | 15 km |
| Seuil de trajet par vélo, trottinette et autres modes actifs | 25 km |
| Jours bien-être envisagés | 5 jours à partir de 15 activités valides dans l’année |
| Rapports décrits | Un profil Power BI restreint et un profil complet |

Les seuils métier sont présentés comme paramètres ajustables. 

### Compétences démontrées

Ingestion événementielle, intégration de broker, modélisation analytique dbt, tests de qualité, orchestration, enrichissement géographique, gestion des accès et restitution BI.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_12_OpenClassrooms_Data_Engineer)

## Projet 13 Passer un système IA du POC au MVP 

### Contexte et objectif

Puls-Events propose de découvrir et de suivre des événements culturels en temps réel. À la suite d'un POC de chatbot RAG, le projet consiste à concevoir le MVP d'un assistant de recommandation plus robuste, évolutif et mesurable, intégré à la plateforme web. Il s'agit d'une étude de conception et de gestion de projet : le MVP n'est pas encore développé.

### Réalisations

- Définition des besoins, des cas d'usage, des storyboards et du périmètre du MVP : catalogue mis à jour chaque jour, réponses sourcées, mémoire conversationnelle, préférences utilisateur et gestion du consentement.
- Constitution du backlog et planification en huit sprints, avec jalons.
- Conception de l'architecture cible et comparaison de fournisseurs cloud par matrice de critères pondérés.
- Estimation des coûts de réalisation et d'exploitation, avec une version complète et une version optimisée.
- Identification des risques et des mesures de sécurité et de conformité RGPD.

### Architecture et fonctionnement

L'API du chatbot constitue le seul point d'entrée public. Elle orchestre la recherche RAG, l'appel au modèle de langage et, si nécessaire, une recherche web. Les bases et les traitements sont placés dans un réseau privé, et les données personnelles sont séparées des données d'événements. PostgreSQL avec pgvector remplace les fichiers FAISS du POC. Un import quotidien d'OpenAgenda enchaîne tests, nettoyage et vectorisation, orchestrés par EventBridge Scheduler et Step Functions.

### Outils et technologies

Méthode Agile (backlog, sprints, jalons). Technologies proposées pour le MVP : Python, Docker, PostgreSQL, pgvector, Amazon ECS avec Fargate, Amazon ECR, Amazon Bedrock, Bedrock Guardrails, EventBridge Scheduler, Step Functions, CloudWatch, X-Ray, Terraform et GitHub Actions.

### Résultats obtenus

| Élément | Résultat ou estimation documentée |
|--|--|
| Product Backlog | 18 user stories et 3 tâches techniques, réparties en 8 épics. Disponible sous Notion. |
| Planning prévisionnel | 8 sprints, du 4 janvier au 28 avril 2027 |
| Architecture technique | déployable dans le cloud, réseau privé, sorties contrôlées |
| Comparaison cloud | AWS, Azure, Google Cloud, OVHcloud, Scaleway |
| Jalons prévus | Socle technique - fin sprint 1, MVP fonctionnel - fin sprint 4, conformité RGPD - fin sprint 6, mise en production - fin sprint 8 |
| Estimation coût build et OPEX | 124 183 € HT (build) et 2 546 € HT par mois (OPEX) |
| Optimisation coût build et OPEX | 102 647 € HT (build) et 1 797 € HT par mois (OPEX) |

La version optimisée reporte le multilingue et l'analyse des tendances, réduit le pilotage et la réserve pour imprévus de 15 % à 10 % chacun, et prévoit un modèle moins coûteux avec des échanges plus courts. Les montants sont des estimations de conception.

### Compétences démontrées

Cadrage de projet IA, gestion de projet Agile, conception d'architecture cloud, comparaison de fournisseurs, estimation budgétaire, analyse des risques et prise en compte du RGPD et de la sécurité.

Dépôt GitHub : [ICI](https://github.com/Sebules/Project_13_OpenClassrooms_Data_Engineer)

## Compétences transversales

| Compétence | Projets où elle est démontrée |
|--|--|
| Exploration et nettoyage de données | Projet 2, Projet 3, Projet 5, Projet 7, Projet 10, Projet 11 |
| Modélisation relationnelle et analytique | Projet 3, Projet 4, Projet 8, Projet 10, Projet 12 |
| Modélisation documentaire et NoSQL | Projet 5, Projet 7 |
| SQL, requêtes et agrégations | Projet 3, Projet 4, Projet 8, Projet 10 |
| Ingestion et migration | Projet 3, Projet 5, Projet 7, Projet 8, Projet 12, Projet 9 |
| Traitement événementiel et streaming | Projet 12, Projet 9 |
| Tests et qualité des données | Projet 5, Projet 8, Projet 10, Projet 11, Projet 12 |
| Orchestration de workflows | Projet 5, Projet 8, Projet 10, Projet 12 |
| Conteneurisation | Projet 5, Projet 6, Projet 7, Projet 8, Projet 10, Projet 12, Projet 9 |
| Cloud et services AWS | Projet 6, Projet 8, Projet 13 |
| Analyse statistique et apprentissage automatique | Projet 2, Projet 6 |
| Recherche vectorielle et RAG | Projet 11, Projet 13 |
| Restitution et visualisation | Projet 2, Projet 3, Projet 4, Projet 7, Projet 10, Projet 12 |
| Documentation et lignage | Projet 3, Projet 4, Projet 8, Projet 12 |
| Cadrage et gestion de projet Agile | Projet 13 |
| Estimation budgétaire et analyse des risques | Projet 13 |

## Valeur ajoutée

Les projets mettent en œuvre des chaînes de traitement documentées, depuis les sources jusqu’aux résultats exploitables. Ils associent contrôles de données aux traitements, illustrent des choix de modélisation adaptés aux usages et proposent des mécanismes de restitution ou d’export. Plusieurs travaux démontrent également l’orchestration, le streaming ou le déploiement conteneurisé, tandis que d’autres se concentrent sur l’analyse exploratoire, les contrôles SQL ou la recherche documentaire augmentée. Le parcours comprend aussi une étude de conception qui prépare le passage d’un prototype d’intelligence artificielle à un produit utilisable par le public. Ce travail relie les choix techniques aux réalités d’un projet, en tenant compte des besoins des utilisateurs, du budget, du calendrier, des risques et de la protection des données personnelles.

## Vue d’ensemble des technologies

| Catégorie | Technologies présentes dans les projets |
|--|--|
| Langages et environnements | Python, SQL, Jupyter Notebook |
| Traitement et analyse | pandas, NumPy, Polars, SciPy, scikit-learn |
| Bases de données | PostgreSQL, MongoDB, DuckDB, SQL Server, FAISS |
| Ingestion et streaming | Airbyte, Redpanda, Kafka, PySpark Structured Streaming |
| Transformation et qualité | dbt, pytest, Soda Core, Pydantic |
| Orchestration | Kestra, AWS EventBridge Scheduler |
| Cloud et exécution | AWS RDS, EC2, ECS Fargate, ECR, Secrets Manager, CloudWatch, Docker |
| Visualisation et exposition | Power BI, Plotly, Folium, Streamlit, BentoML |
| Recherche augmentée et langage | LangChain, Sentence Transformers, Ollama, Mammouth.ai |
| Géospatial | PostGIS, GeoPandas, Shapely, Google Maps Routes API |

## Conclusion

Ce portfolio rassemble des réalisations couvrant la collecte, la préparation, la modélisation, la transformation, le contrôle et la diffusion de données. Les démonstrations vont de l’analyse SQL et des migrations NoSQL aux pipelines ELT et streaming, ainsi qu’à une API de prédiction et un assistant RAG. Il se termine par la conception d’un assistant de recommandation culturelle, pensé pour passer du prototype à un service en ligne sécurisé et suivi dans la durée. L’ensemble montre une progression qui part de la manipulation des données et mène jusqu’à la préparation d’un projet d’intelligence artificielle dans toutes ses dimensions, techniques, humaines et budgétaires.
