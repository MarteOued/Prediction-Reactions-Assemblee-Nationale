# Prédiction des réactions politiques à l'Assemblée nationale
**Projet Master 2 MALIA / MIASHS**

## Objectif
Développer un système capable de prédire les réactions positives et négatives des groupes politiques de l'Assemblée nationale à partir du texte des questions au gouvernement.

## Étapes du projet
1. Extraction des questions et didascalies depuis les comptes rendus XML.
2. Génération automatique des labels à l'aide de modèles de langage.
3. Comparaison des approches générative et non générative, en zero-shot et few-shot.
4. Entraînement de deux encodeurs français avec LoRA.
5. Évaluation et comparaison des performances.

## Organisation
* `notebooks/` : notebooks Google Colab.
* `src/` : code Python réutilisable.
* `data/` : données locales non versionnées.
* `reports/` : rapport final.

## Modèles
* CamemBERTav2
* FlauBERT (modèle de comparaison proposé)

## Environnement
Google Colab, GPU T4, Hugging Face, Transformers, PEFT, PyTorch.

## Auteurs
Projet réalisé en binôme dans le cadre du Master 2.