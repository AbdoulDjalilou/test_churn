# Prédiction du Churn - Test Pratique Togo AI Lab

## 1. Présentation du projet
Ce projet vise à auditer la qualité des données d'abonnés, analyser la campagne pilote de rétention (`RetentionCampaign`) ainsi que l'impact du temps d'attente au support (`LastMonthSupportWaitMin`), puis entraîner un modèle calibré estimant la probabilité de résiliation (`Churn = 1`) le mois suivant la date du snapshot.

## 2. Installation de l'environnement
```bash
python -m venv .venv
source .venv/bin/activate  # Sous Windows : .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
