# Uber Data Analytics - Pipeline ETL de Production

![Architecture](images/architecture.png)

## 📝 Description du Projet
Ce projet consiste à mettre en place un **pipeline ETL complet** pour transformer des données brutes Uber en insights exploitables via des dashboards interactifs.  
L'objectif principal était d'optimiser l'analyse des trajets, comprendre les tendances temporelles et géographiques, et fournir des KPIs aux équipes opérationnelles.

---

## 🎯 Problématique Business
L'équipe analytics d'Uber était confrontée à plusieurs défis :
- Données brutes non exploitables (10+ millions de lignes au format Parquet avec types incorrects)
- Absence de structure analytique (table plate sans modélisation dimensionnelle)

Résultat : délais d'analyse trop longs et incapacité à prendre des décisions basées sur les données en temps réel.

---

## 🏗️ Architecture de la Solution
Approche **Médallion** :  
Bronze (Raw Parquet) → Silver (Cleaned Data) → Gold (Star Schema) → Analytics Layer

---

Stack technologique :  
- **Ingestion** : Pandas + GCS (Google Cloud Storage)  
- **ETL / Orchestration** : Mage AI Pipelines automatisées  
- **Warehouse** : Google BigQuery  
- **Visualisation** : Looker Studio  

![Star Schema](images/starschema.png)

---

## 🛠️ Étapes Clés du Projet

### 1️⃣ Exploration & Prototypage
- Analyse des données brutes dans Jupyter
- Identification des problèmes : types incorrects, valeurs manquantes, doublons
- Statistiques descriptives et distribution des variables

### 2️⃣ Nettoyage Silver Layer
- Conversion des types (`Object` → `DateTime`)
- Gestion des doublons et validation métier
- Création de nouvelles features :  
  - `trip_duration` (durée du trajet)  
  - `avg_speed_mph` (vitesse moyenne)  
  - `pickup_hour`, `pickup_day_of_week`, `is_weekend`

### 3️⃣ Modélisation Gold Layer
- Schéma en étoile : Table de faits + 7 dimensions
- Création d'un `trip_id` unique comme clé primaire
- Préparation des tables pour l'analyse multi-dimensionnelle

### 4️⃣ Industrialisation & Orchestration Mage AI
- Passage du prototypage Jupyter à pipelines Mage AI automatisées
- Exécution sur VM Compute Engine
- Gestion sécurisée des données via GCS et service account pour BigQuery

### 5️⃣ Déploiement sur BigQuery
- Loader → Transformer → Exporter
- Tables nettoyées et structurées disponibles pour les analystes

### 6️⃣ Couche Analytique & Dashboard

![Dashboard Looker](images/dashboardlooker.png)

---


