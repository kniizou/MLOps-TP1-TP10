# MLOps — TP1 à TP10

**Réalisé par : ASSAHILI Kenza**

EMSI Rabat — 5ème année  
Intelligence Artificielle et Sciences des Données

## Présentation

Travaux pratiques du module Déploiement d'applications
intelligentes, appliqués à la détection de fraude bancaire.

## Technologies

- Python, pandas, NumPy et scikit-learn
- MLflow et DVC
- FLAML et H2O AutoML
- Prefect, Orange et Node-RED
- SHAP, LIME, Fairlearn et InterpretML
- Flask, FastAPI, Docker et Kubernetes

## Installation

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Génération des données

```bash
python donnees.py
```

## Lancement de MLflow

```bash
mlflow server --host 127.0.0.1 --port 5001 \
  --backend-store-uri sqlite:///mlflow.db
```

## Exécution du TP1

Dans un deuxième terminal, avec l'environnement activé :

```bash
bash run_tp1.sh
```

## Pipeline DVC

```bash
dvc repro
```

## Préparation des modèles pour les API

Après entraînement :

```bash
mkdir -p fraude-api/models tp10-api/models
cp models/model.pkl fraude-api/models/
cp models/model.pkl tp10-api/models/
```

## Organisation du projet

- src/ : scripts d'entraînement, AutoML et explicabilité
- data/ : fichiers de suivi DVC
- reports/ : résultats et métriques
- workflows/ : workflows Orange
- nodered/ : orchestration Node-RED
- fraude-api/ : API, Docker et Kubernetes
- tp10-api/ : sécurisation et tests des API

## Gestion des fichiers

Les environnements virtuels, modèles entraînés,
données générées, caches, secrets et artéfacts MLflow
ne sont pas versionnés dans Git.

Les données et les modèles doivent être régénérés
localement avant l'exécution des scripts concernés.
