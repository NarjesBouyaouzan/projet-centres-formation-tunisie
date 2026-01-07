🏆 Analyse des Centres de Formation Sportifs en Tunisie
📋 Description du Projet
Projet d'analyse statistique et de visualisation des données sur la répartition des centres de formation et des infrastructures sportives en Tunisie. Cette étude porte sur l'évolution et la distribution géographique des structures sportives tunisiennes entre 1985 et 2007.
🎯 Objectifs

Analyser la distribution géographique des structures sportives par gouvernorat
Étudier l'évolution temporelle des créations de centres de formation
Identifier les types de structures dominants
Produire des visualisations professionnelles pour l'aide à la décision
Comprendre les disparités régionales en matière d'infrastructures sportives

📊 Dataset
Source: data.gov.tn
Contenu:

Centres de formation pour jeunes athlètes
Centres nationaux de stages
Instituts supérieurs de sport
Complexes sportifs
Infrastructures en cours de création

Variables analysées:

Nom de la structure
Type de structure
Localisation (Gouvernorat)
Année de création
Catégorie d'activité

🛠️ Technologies Utilisées

Langage: R version 4.x
IDE: RStudio
Packages:

tidyverse - Manipulation et transformation des données
ggplot2 - Création de graphiques
dplyr - Traitement des données
readr - Lecture de fichiers CSV
stringr - Manipulation de chaînes de caractères
RColorBrewer - Palettes de couleurs



📁 Structure du Projet
projet_centres_formation/
│
├── data/                                    # Données sources
│   └── repartition_des_centres_de_formation_et_des_stages.csv
│
├── scripts/                                 # Scripts R
│   └── analyse_complete.R                   # Script principal
│
├── graphs/                                  # Graphiques générés
│   ├── 01_repartition_par_type.png
│   ├── 02_top15_gouvernorats.png
│   ├── 03_repartition_circulaire.png
│   ├── 04_evolution_temporelle.png
│   └── 05_heatmap_gouvernorats.png
│
├── results/                                 # Résultats statistiques
│   ├── stats_par_type.csv
│   ├── stats_par_gouvernorat.csv
│   └── evolution_temporelle.csv
│
├── presentation/                            # Slides et documents
│   └── presentation_projet.pptx
│
└── README.md                                # Documentation
📈 Résultats Principaux
1. Répartition par Type de Structure

Centres de Formation: Structures principales pour la formation des jeunes athlètes
Centres Nationaux: Infrastructure d'élite pour les stages nationaux
Instituts Supérieurs: Formation académique et sportive de haut niveau
Autres structures: Complexes sportifs et infrastructures diverses

2. Distribution Géographique
Top 5 des Gouvernorats:

Tunis - Concentration majeure des infrastructures
Sfax - Deuxième pôle sportif national
Ben Arous - Proximité avec la capitale
Nabeul - Infrastructure côtière développée
Sousse - Centre régional important

3. Évolution Temporelle (1985-2007)

1985-1990: Début du développement des infrastructures
1990-2000: Période de croissance modérée
2000-2007: Intensification des créations de centres

4. Insights Clés

Forte concentration des structures dans la région du Grand Tunis
Disparités régionales importantes entre le nord et le sud
Développement progressif des infrastructures sportives sur 22 ans
Diversification des types de structures au fil du temps

🔧 Installation et Utilisation
Prérequis

R (version 4.0 ou supérieure)
RStudio
Connexion Internet pour l'installation des packages

Étapes d'Installation

Cloner le repository

bashgit clone https://github.com/votre-username/projet-centres-formation.git
cd projet-centres-formation

Installer les packages R nécessaires

rinstall.packages("tidyverse")
install.packages("ggplot2")
install.packages("dplyr")
install.packages("stringr")
install.packages("RColorBrewer")

Exécuter le script principal

rsource("scripts/analyse_complete.R")
📊 Visualisations
Graphique 1: Répartition par Type de Structure
Diagramme en barres montrant la distribution des différents types de structures sportives.
Graphique 2: Top 15 Gouvernorats
Classement des gouvernorats selon le nombre de structures implantées.
Graphique 3: Diagramme Circulaire
Proportions relatives des différents types de structures.
Graphique 4: Évolution Temporelle
Courbe d'évolution des créations de structures de 1985 à 2007.
Graphique 5: Carte de Chaleur
Matrice croisée gouvernorat × type de structure pour identifier les concentrations.
📝 Méthodologie

Collecte des données: Import du fichier CSV officiel
Nettoyage: Suppression des lignes vides et normalisation
Transformation: Extraction des gouvernorats et classification des types
Analyse descriptive: Calcul des statistiques (moyennes, totaux, proportions)
Visualisation: Création de 5 graphiques professionnels
Interprétation: Analyse des tendances et des disparités régionales


[Nom du professeur] pour l'encadrement
Communauté R pour les ressources et documentation


⭐ Si ce projet vous a été utile, n'hésitez pas à lui donner une étoile !
📌 Dernière mise à jour: Janvier 2025
