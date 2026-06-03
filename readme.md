# Analyse du Dataset E-Commerce Brésilien (Olist)

Projet d'analyse de données réalisé à partir du dataset public Olist disponible sur Kaggle, utilisant Python, Pandas, SQL et des outils de visualisation de données.

---

## 📋 Présentation du projet

Ce projet consiste à analyser le dataset public de la plateforme e-commerce brésilienne Olist, contenant environ 100 000 commandes réalisées entre 2016 et 2018 sur plusieurs marketplaces au Brésil.

L'objectif principal est d'extraire des informations métier pertinentes afin de mieux comprendre :

* les performances commerciales
* le comportement des clients
* la satisfaction client
* les performances logistiques
* les catégories de produits les plus performantes
* les performances des vendeurs

Ce projet met en pratique plusieurs compétences clés du métier de Data Analyst :

* nettoyage de données
* analyse exploratoire
* manipulation de données avec Pandas
* visualisation de données
* storytelling métier
* analyse SQL

---

## 📊 Description du dataset

Le dataset contient plusieurs tables relationnelles représentant différents aspects d'une plateforme e-commerce :

### Tables principales

* `orders` : informations sur les commandes
* `customers` : informations clients
* `products` : informations produits
* `order_items` : détails des articles commandés
* `payments` : informations de paiement
* `reviews` : avis clients
* `sellers` : informations vendeurs
* `geolocation` : données géographiques

### Caractéristiques du dataset

* Environ 100 000 commandes
* Données commerciales réelles anonymisées
* Données multi-dimensionnelles
* Informations logistiques
* Avis clients
* Données géographiques
* Historique des ventes sur plusieurs années

**Source du dataset :**

* Kaggle
* Brazilian E-Commerce Public Dataset by Olist

---

## 🎯 Objectifs d'analyse

Ce projet cherche à répondre à plusieurs problématiques métier importantes.

### Analyse des ventes

* Comment évoluent les ventes dans le temps ?
* Quels mois génèrent le plus de revenus ?
* Quelles catégories de produits sont les plus performantes ?
* Quels produits génèrent le plus de chiffre d'affaires ?

### Analyse des clients

* Quel est le panier moyen des clients ?
* Quels clients achètent le plus ?
* Existe-t-il des clients fidèles ?
* Quels comportements d'achat peut-on identifier ?

### Analyse logistique

* Quel est le délai moyen de livraison ?
* Les retards de livraison influencent-ils la satisfaction client ?
* Quelles régions subissent les délais les plus importants ?

### Analyse des vendeurs

* Quels vendeurs réalisent les meilleures performances ?
* Quels vendeurs génèrent le plus de revenus ?
* Quels vendeurs ont les meilleures évaluations clients ?

### Analyse de la satisfaction client

* Quelle est la distribution des notes clients ?
* Quels facteurs influencent les avis négatifs ?
* Quelles catégories de produits reçoivent les moins bonnes notes ?

### Analyse des paiements

* Quels moyens de paiement sont les plus utilisés ?
* Quels moyens de paiement génèrent les paniers les plus élevés ?

---

## 🔧 Technologies utilisées

### Langages
* Python
* SQL

### Bibliothèques Python
* **Pandas** - Manipulation de données
* **NumPy** - Calculs numériques
* **Matplotlib** & **Seaborn** - Visualisation statique
* **Plotly** - Visualisation interactive
* **Scikit-learn** - Machine Learning
* **SQLAlchemy** - ORM SQL

### Environnement de travail
* Jupyter Notebook / JupyterLab
* PostgreSQL (optionnel)

### Outils complémentaires (optionnels)
* Power BI
* Streamlit
* Docker

---

## 📁 Structure du projet

```
brazilian-ecommerce-analysis/
│
├── venv/                         # Environnement virtuel Python
│
├── data/
│   ├── raw/                      # Données brutes originales
│   └── processed/                # Données nettoyées/traitées
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_sales_analysis.ipynb
│   ├── 04_customer_analysis.ipynb
│   ├── 05_delivery_analysis.ipynb
│   └── 06_reviews_analysis.ipynb
│
├── sql/
│   ├── schema.sql
│   └── analysis_queries.sql
│
├── images/
│   ├── charts/
│   └── dashboard/
│
├── reports/
│   └── business_insights.md
│
├── requirements.txt              # Dépendances Python
├── .gitignore                    # Fichiers à ignorer
├── README.md                     # Ce fichier
└── SETUP_GUIDE.md               # Plan d'analyse détaillé
```

---

## ⚙️ Installation Rapide

### Prérequis

* Python 3.8+
* pip
* Git

### Étape 1 : Créer l'environnement virtuel

```bash
python3 -m venv venv
source venv/bin/activate        # Sur macOS/Linux
# ou
venv\Scripts\activate           # Sur Windows
```

### Étape 2 : Installer les dépendances

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

**⏱️ Cela peut prendre 5-10 minutes selon votre connexion.**

### Étape 3 : Organiser les données

```bash
# Créer les dossiers
mkdir -p data/raw data/processed images

# Placer les fichiers CSV dans data/raw/
# - olist_customers_dataset.csv
# - olist_order_reviews_dataset.csv
# - olist_sellers_dataset.csv
```

### Étape 4 : Lancer Jupyter

```bash
jupyter notebook
```

Accédez à `http://localhost:8888`

---

## 🚀 Démarrer l'Analyse

1. Ouvrez Jupyter Notebook/Lab
2. Consultez **SETUP_GUIDE.md** pour le plan d'action détaillé
3. Commencez par `notebooks/01_data_cleaning.ipynb`
4. Suivez les étapes dans l'ordre numérique

---

## 📊 Analyses réalisées

### Analyse temporelle des ventes
* Évolution mensuelle du chiffre d'affaires
* Saisonnalité des ventes
* Croissance de la plateforme

### Analyse des catégories de produits
* Catégories les plus vendues
* Catégories générant le plus de revenus
* Catégories les mieux notées

### Analyse des clients
* Panier moyen
* Fréquence d'achat
* Répartition géographique

### Analyse logistique
* Délais moyens de livraison
* Impact des retards sur les avis
* Performance par région

### Analyse des avis clients
* Distribution des notes
* Relation satisfaction-livraison
* Causes d'insatisfaction

### Analyse des vendeurs
* Vendeurs les plus performants
* Revenus générés
* Qualité de service

---

## 💡 Principaux insights métier

### Croissance des ventes

Les ventes ont fortement augmenté entre 2017 et 2018, traduisant une croissance rapide de la plateforme.

### Satisfaction client

La majorité des clients attribuent des notes de 4 ou 5 étoiles, indiquant une satisfaction globale élevée.

### Impact des retards de livraison

Les commandes livrées en retard reçoivent significativement plus d'avis négatifs.

### Catégories les plus rentables

Les catégories électroniques et ameublement génèrent une part importante du chiffre d'affaires.

### Moyens de paiement

Les paiements par carte bancaire représentent la majorité des transactions.

---

## 🔄 Commandes Utiles

### Gestion de l'environnement
```bash
# Désactiver l'environnement
deactivate

# Voir les paquets installés
pip list

# Mettre à jour les dépendances
pip freeze > requirements.txt
```

### Jupyter
```bash
# Arrêter Jupyter
Ctrl + C

# Exporter en HTML
jupyter nbconvert --to html notebooks/01_data_cleaning.ipynb

# Exporter en PDF
jupyter nbconvert --to pdf notebooks/01_data_cleaning.ipynb
```

### Git
```bash
git add .
git commit -m "Description des changements"
git push origin main
```

---

## ❓ Dépannage

### Erreur : "command not found: python"
```bash
python3 --version
python3 -m venv venv
```

### Erreur : "ModuleNotFoundError"
```bash
# Vérifier que venv est activé
pip install -r requirements.txt
```

### Jupyter ne démarre pas
```bash
pip uninstall jupyter -y
pip install jupyter jupyterlab
jupyter notebook --port=8889
```

---

## 🎓 Prochaines Étapes

1. ✅ Consulter **SETUP_GUIDE.md** pour le plan d'analyse
2. ✅ Parcourir `01_data_cleaning.ipynb`
3. ✅ Exécuter les analyses dans `02_exploratory_analysis.ipynb`
4. ✅ Créer vos propres questions métier
5. ✅ Documenter vos trouvailles
6. ✅ Partager vos insights

---

## 🏆 Améliorations Possibles

* Prédiction des ventes
* Segmentation client (RFM, Clustering)
* Analyse NLP des commentaires clients
* Dashboard interactif (Streamlit/Power BI)
* Analyse géospatiale
* Détection des vendeurs à risque
* Modèle de prédiction de satisfaction client
* API REST pour les données

---

## 👤 Auteur

**Yoann Lasm**

Développeur FullStack & Data Analyst

* GitHub : https://github.com/YOLS225
* LinkedIn : www.linkedin.com/in/herwann-marc-yoann-lasm-342432241

---

**Bonne analyse ! 🚀📊**

*Dernière mise à jour : Juin 2026*
