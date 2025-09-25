# Soaring Optimiser

Un projet d'optimisation de vol à voile développé en Python pour analyser et optimiser les trajectoires de planeurs en utilisant les données de thermiques et de circuits de vol.

## 📋 Description

Ce projet fait partie d'un TIPE (Travaux d'Initiative Personnelle Encadrés) qui vise à optimiser les trajectoires de vol à voile en analysant :
- Les données de vol IGC (International Gliding Commission)
- Les thermiques disponibles sur un circuit
- L'optimisation des phases de transition et d'ascendance

Le système permet d'analyser les meilleures ascendances dans un rayon de 23 à 41 km et de créer des circuits optimisés pour les planeurs.

## 🛠️ Fonctionnalités

### 1. Extraction de données (Extraction.ipynb)
- **Conversion IGC vers JSON** : Conversion des fichiers de vol IGC en format JSON
- **Extraction d'altitude** : Analyse des données d'altitude et de temps de vol
- **Traitement des données temporelles** : Conversion et formatage des données temporelles

### 2. Analyse de circuit (Circuit.ipynb)
- **Définition de circuits** : Gestion des points de passage avec coordonnées GPS
- **Phases de vol** :
  - Phase de transition (déplacement horizontal jusqu'à 500m d'altitude minimale)
  - Phase ascendante (montée jusqu'à 1500m d'altitude)
- **Sélection d'ascendances** : Choix optimal des thermiques dans une zone définie
- **Zone d'analyse** : Maximum 41km de long et 2km de large centrée sur le plus court chemin



## 📊 Structure des données

### Circuits
Les circuits sont définis par des points de passage avec leurs coordonnées GPS

### Thermiques
Les données de thermiques incluent la position et l'intensité

## 📁 Structure du projet

```
soaring-optimiser/
├── Circuit.ipynb              # Analyse et optimisation des circuits
├── Extraction.ipynb           # Extraction et traitement des données IGC
├── TIPE presentation.pdf      # Présentation du projet
├── data/                      # Données du projet
│   ├── altitude.json          # Données d'altitude
│   ├── pcc_circuit.json       # Circuit de référence
│   ├── new_thermals.json      # Données de thermiques
│   ├── France.geojson         # Données géographiques
│   └── ...                    # Autres fichiers de données
└── thermalmap/                # Cartes thermiques
    └── 2022_thermals.brokjson.zip
```

## 🚀 Installation et utilisation

### Prérequis
```bash
pip install numpy matplotlib shapely aerofiles json
```

### Utilisation

1. **Extraction des données IGC** :
   ```python
   # Dans Extraction.ipynb
   igc_to_json('votre_fichier.igc', 'donnees_extraites.json')
   ```

2. **Analyse de circuit** :
   ```python
   # Dans Circuit.ipynb
   circuit = Circuit("data/pcc_circuit.json")
   ```


## 🎯 Paramètres de vol

- **Vitesse initiale** : 130 km/h
- **Altitude initiale** : 1500m
- **Altitude minimale** : 500m
- **Altitude maximale** : 1500m
- **Rayon de recherche des thermiques** : 23-41 km ( pour un planeur de type pégase )
- **Largeur de la zone d'analyse** : 2 km

## 📈 Résultats

Le projet permet de :
- Identifier les meilleures ascendances sur un circuit donné
- Optimiser les phases de transition entre les thermiques
- Calculer les trajectoires les plus efficaces
- Analyser les performances de vol réelles à partir de données IGC

## 🔬 Contexte académique

Ce projet s'inscrit dans le cadre d'un TIPE (Travaux d'Initiative Personnelle Encadrés) et explore l'application des mathématiques et de l'informatique à l'optimisation du vol à voile.
