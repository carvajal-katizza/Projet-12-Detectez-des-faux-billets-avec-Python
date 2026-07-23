# Projet-12-Detectez-des-faux-billets-avec-Python
Projet 12 du parcours Data Analyst (OpenClassrooms) : L'objectif est de développer, pour l'Organisation nationale de lutte contre le faux-monnayage (ONCFM), un algorithme de Machine Learning capable de détecter les faux billets à partir de leurs caractéristiques géométriques (longueur, hauteurs, marges, diagonale).

---

## 🎯 Objectifs du projet
- Réaliser l'analyse exploratoire des données géométriques des billets et vérifier l'absence de valeurs manquantes et de valeurs aberrantes (boîte à moustache, analyse IQR).
- Prétraiter les données : partition entraînement/test (80/20), imputation des valeurs manquantes par la médiane, normalisation avec StandardScaler.
- Entraîner et comparer plusieurs modèles de classification (régression logistique, KNN, Random Forest) ainsi qu'un modèle non supervisé (K-means).
- Évaluer et sélectionner le modèle le plus performant à l'aide de métriques adaptées (accuracy, recall, faux positifs/négatifs, ROC AUC).
- Valider la stabilité du modèle retenu par validation croisée et optimiser ses hyperparamètres (paramètre C).
- Interpréter les résultats du modèle grâce à une analyse SHAP afin d'identifier les dimensions les plus discriminantes.
- Livrer un script Python opérationnel permettant de prédire l'authenticité de nouveaux billets à partir d'un fichier CSV ou de valeurs individuelles.

---

## ✅ Compétences visées
- Nettoyer et prétraiter des données avec Python (Pandas, SimpleImputer, StandardScaler).
- Réaliser une analyse exploratoire des données et détecter les valeurs manquantes et aberrantes.
- Mettre en œuvre et comparer des modèles de classification supervisée (régression logistique, KNN, Random Forest) et non supervisée (K-means) avec Scikit-learn.
- Évaluer la performance d'un modèle à l'aide de métriques adaptées (accuracy, recall, ROC AUC) et d'une validation croisée.
- Optimiser les hyperparamètres d'un modèle de Machine Learning.
- Interpréter un modèle grâce à l'analyse SHAP pour en expliquer les décisions.
- Construire un pipeline de production réutilisable et un script de test opérationnel sur de nouvelles données.

---

## 📁 Livrables
- `README.md` → contexte, objectifs, compétences.
- Carvajal_Katizza_1_notebook_analyses_042026.ipynb → notebook d'analyse exploratoire, prétraitement, entraînement, évaluation et interprétation des modèles.
- Carvajal_Katizza_2_script_test_042026.ipynb → script de test du modèle final sur de nouvelles données (fichier CSV ou valeurs individuelles saisies).
- Carvajal_Katizza_3_presentation_042026.pdf → support de présentation du contexte, de la méthodologie, des résultats et de la conclusion.

---

## 🛠️ Outils utilisés
**Outils** : Python, Pandas, NumPy, Scikit-learn (LogisticRegression, KNN, Random Forest, K-means), SHAP, Joblib, Matplotlib/Seaborn, Jupyter Notebook.

---

## 👤 À propos
- **Autrice** : Katizza Carvajal
