################################################################################
# PROJET R: ANALYSE DES CENTRES DE FORMATION SPORTIFS EN TUNISIE
# Auteur: Narjes
# Date: Janvier 2026
# Description: Analyse des centres de formation et infrastructures sportives
################################################################################

# ==============================================================================
# 1. CHARGEMENT DES PACKAGES
# ==============================================================================
library(tidyverse)
library(readr)
library(ggplot2)
library(dplyr)
library(stringr)
library(RColorBrewer)

# ==============================================================================
# 2. CONFIGURATION DU PROJET
# ==============================================================================
# Créer les dossiers nécessaires dans le projet s'ils n'existent pas
if (!dir.exists("graphs")) dir.create("graphs")
if (!dir.exists("results")) dir.create("results")

# ==============================================================================
# 3. IMPORTATION DES DONNÉES
# ==============================================================================
# Lecture du fichier présent dans le dossier du projet
data <- read_delim("repartition_des_centres_de_formation_et_des_stages.csv", 
                   delim = ";",
                   locale = locale(encoding = "UTF-8"),
                   col_names = FALSE)

# Renommer les 6 colonnes réelles du fichier
colnames(data) <- c("Nom_Centre", "Type", "Localisation", "Nombre", 
                    "Annee", "Categorie_Remarque")

cat("=== APERÇU DES DONNÉES ===\n")
print(head(data, 10))

# ==============================================================================
# 4. NETTOYAGE ET PRÉPARATION DES DONNÉES
# ==============================================================================
data_clean <- data %>%
  # Supprimer les lignes de titres ou de totaux
  filter(!is.na(Nom_Centre)) %>%
  filter(!str_detect(Nom_Centre, "Source:|Total|^$|Répartition")) %>%
  mutate(
    # Nettoyage du type de structure
    Type_Structure = case_when(
      str_detect(Nom_Centre, "Centre de formation") ~ "Centre de Formation",
      str_detect(Nom_Centre, "Centre National") ~ "Centre National",
      str_detect(Nom_Centre, "Institut") ~ "Institut Supérieur",
      str_detect(Nom_Centre, "Les Centres") ~ "Centres en Cours",
      TRUE ~ "Autres Infrastructures"
    ),
    # Extraction du Gouvernorat (souvent dans la colonne Localisation)
    Gouvernorat = str_trim(Localisation),
    # Conversion de l'année en numérique
    Annee_Num = as.numeric(str_extract(Annee, "\\d{4}")),
    # Conversion du nombre en numérique
    Nombre = as.numeric(Nombre)
  ) %>%
  # Remplacer les NA dans Nombre par 1 (valeur par défaut pour un centre)
  mutate(Nombre = ifelse(is.na(Nombre), 1, Nombre))

# ==============================================================================
# 5. ANALYSE STATISTIQUE
# ==============================================================================
# Par type
stats_type <- data_clean %>%
  group_by(Type_Structure) %>%
  summarise(Nombre_Total = n()) %>%
  mutate(Pourcentage = round(Nombre_Total / sum(Nombre_Total) * 100, 1))

# Par gouvernorat
stats_gouvernorat <- data_clean %>%
  group_by(Gouvernorat) %>%
  summarise(Nombre_Centres = n()) %>%
  arrange(desc(Nombre_Centres))

# Évolution
stats_annee <- data_clean %>%
  filter(!is.na(Annee_Num)) %>%
  group_by(Annee_Num) %>%
  summarise(Nombre_Creations = n())

# Sauvegarde des résultats
write_csv(stats_type, "results/stats_par_type.csv")
write_csv(stats_gouvernorat, "results/stats_par_gouvernorat.csv")

# ==============================================================================
# 6. GRAPHIQUE 1: RÉPARTITION PAR TYPE
# ==============================================================================
graph1 <- ggplot(stats_type, aes(x = reorder(Type_Structure, -Nombre_Total), y = Nombre_Total, fill = Type_Structure)) +
  geom_bar(stat = "identity") +
  geom_text(aes(label = Nombre_Total), vjust = -0.5, fontface = "bold") +
  labs(title = "Structures Sportives par Type", x = "Type", y = "Nombre") +
  theme_minimal() + theme(legend.position = "none") +
  scale_fill_brewer(palette = "Set2")

ggsave("graphs/01_repartition_par_type.png", graph1, width = 10, height = 7)

# ==============================================================================
# 7. GRAPHIQUE 2: TOP GOUVERNORATS
# ==============================================================================
graph2 <- ggplot(head(stats_gouvernorat, 12), aes(x = reorder(Gouvernorat, Nombre_Centres), y = Nombre_Centres, fill = Nombre_Centres)) +
  geom_bar(stat = "identity") +
  coord_flip() +
  labs(title = "Top 12 Gouvernorats", x = "Gouvernorat", y = "Nombre de Centres") +
  theme_minimal() + scale_fill_gradient(low = "lightblue", high = "darkblue")

ggsave("graphs/02_top_gouvernorats.png", graph2, width = 10, height = 7)

# ==============================================================================
# 8. GRAPHIQUE 3: DIAGRAMME CIRCULAIRE
# ==============================================================================
graph3 <- ggplot(stats_type, aes(x = "", y = Pourcentage, fill = Type_Structure)) +
  geom_bar(stat = "identity", width = 1) +
  coord_polar("y", start = 0) +
  geom_text(aes(label = paste0(Pourcentage, "%")), position = position_stack(vjust = 0.5)) +
  labs(title = "Répartition Proportionnelle") +
  theme_void()

ggsave("graphs/03_repartition_circulaire.png", graph3, width = 8, height = 8)

# ==============================================================================
# 9. GRAPHIQUE 4: ÉVOLUTION TEMPORELLE
# ==============================================================================
graph4 <- ggplot(stats_annee, aes(x = Annee_Num, y = Nombre_Creations)) +
  geom_line(size = 1, color = "blue") +
  geom_point(size = 3) +
  labs(title = "Évolution des Créations (1985-2007)", x = "Année", y = "Nombre") +
  theme_minimal()

ggsave("graphs/04_evolution_temporelle.png", graph4, width = 10, height = 6)

# ==============================================================================
# 10. GRAPHIQUE 5: CARTE DE CHALEUR (HEATMAP)
# ==============================================================================
heatmap_data <- data_clean %>%
  group_by(Gouvernorat, Type_Structure) %>%
  summarise(Nb = n(), .groups = 'drop')

graph5 <- ggplot(heatmap_data, aes(x = Type_Structure, y = Gouvernorat, fill = Nb)) +
  geom_tile(color = "white") +
  scale_fill_gradient(low = "white", high = "orange") +
  labs(title = "Heatmap: Gouvernorat vs Type") +
  theme_minimal() + theme(axis.text.x = element_text(angle = 45, hjust = 1))

ggsave("graphs/05_heatmap_gouvernorats.png", graph5, width = 12, height = 10)

# ==============================================================================
# 11. RAPPORT FINAL
# ==============================================================================
cat("\n===============================================================\n")
cat("        RAPPORT FINAL - ANALYSE COMPLÉTÉE AVEC SUCCÈS         \n")
cat("===============================================================\n")
cat("📊 Total de structures analysées:", nrow(data_clean), "\n")
cat("📈 Fichiers générés dans 'graphs/' et 'results/'\n")
cat("===============================================================\n")

