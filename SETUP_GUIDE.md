# 🚀 Guide de Configuration - Analyse E-Commerce Brésilien Olist

Ce guide vous accompagne étape par étape pour configurer et exécuter le projet d'analyse du dataset Olist.

---

## 📋 Prérequis

Avant de commencer, assurez-vous d'avoir les éléments suivants installés sur votre machine :

- **Python 3.8+** ou supérieur
- **Git** pour la gestion de version
- **pip** (gestionnaire de paquets Python)
- **Terminal/Command Prompt** ou IDE (VSCode, PyCharm, etc.)

### Vérifier l'installation

```bash
# Vérifier Python
python --version
# ou
python3 --version

# Vérifier pip
pip --version

# Vérifier Git
git status
```

---

## 📁 Structure du Projet

```
brazilian-ecommerce-analysis/
│
├── data/                           # Données du projet
│   ├── raw/                        # Données brutes (originales)
│   └── processed/                  # Données nettoyées/traitées
│
├── notebooks/                      # Notebooks Jupyter pour analyses
│   ├── 01_data_cleaning.ipynb     # Nettoyage des données
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_sales_analysis.ipynb
│   ├── 04_customer_analysis.ipynb
│   ├── 05_delivery_analysis.ipynb
│   └── 06_reviews_analysis.ipynb
│
├── sql/                            # Scripts SQL
│   ├── schema.sql                  # Structure des tables
│   └── analysis_queries.sql        # Requêtes d'analyse
│
├── images/                         # Visualisations & charts
│
├── reports/                        # Rapports et insights
│
├── requirements.txt                # Dépendances Python
├── .gitignore                      # Fichiers à ignorer dans Git
├── README.md                       # Documentation principale
└── SETUP_GUIDE.md                 # Ce fichier
```

---

## 🔧 Installation et Configuration

### **Étape 1 : Cloner ou Accéder au Projet**

```bash
# Si vous clonez le projet
git clone https://github.com/YOLS225/brazilian-ecommerce-analysis.git
cd brazilian-ecommerce-analysis

# Ou accédez au dossier existant
cd "/Users/Yoann/YOANN_DEV/Brazilian E-Commerce Dataset"
```

### **Étape 2 : Créer un Environnement Virtuel**

Un environnement virtuel isole les dépendances du projet de votre système.

**Sur macOS/Linux :**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Sur Windows :**
```cmd
python -m venv venv
venv\Scripts\activate
```

Vous devriez voir `(venv)` au début de votre ligne de commande.

### **Étape 3 : Installer les Dépendances**

```bash
# Mettre à jour pip
pip install --upgrade pip

# Installer toutes les dépendances
pip install -r requirements.txt
```

⏱️ Cette étape peut prendre 5-10 minutes selon votre connexion.

### **Étape 4 : Organiser les Données**

```bash
# Créer les dossiers nécessaires
mkdir -p data/raw data/processed images

# Placer les fichiers CSV dans data/raw
# - olist_customers_dataset.csv
# - olist_order_reviews_dataset.csv
# - olist_sellers_dataset.csv
# (et autres fichiers Olist)
```

---

## 📊 Démarrer l'Analyse

### **Lancer Jupyter Notebook**

```bash
# Assurez-vous que l'environnement virtuel est activé
jupyter notebook
```

Cela ouvrira une interface web à `http://localhost:8888`

### **Lancer JupyterLab (Alternative)**

```bash
jupyter lab
```

### **Accéder aux Notebooks**

1. Ouvrez la page d'accueil Jupyter
2. Naviguez vers le dossier `notebooks/`
3. Ouvrez les fichiers `.ipynb` dans l'ordre :
   - `01_data_cleaning.ipynb` → Nettoyage
   - `02_exploratory_analysis.ipynb` → Exploration
   - `03_sales_analysis.ipynb` → Analyse des ventes
   - Et ainsi de suite...

---

## 🗄️ Configuration PostgreSQL (Optionnel)

Si vous souhaitez utiliser PostgreSQL pour l'analyse SQL :

### **Installer PostgreSQL**

**macOS (avec Homebrew) :**
```bash
brew install postgresql
brew services start postgresql
```

**Windows :**
Télécharger depuis [postgresql.org](https://www.postgresql.org/download/windows/)

**Linux (Ubuntu/Debian) :**
```bash
sudo apt-get install postgresql postgresql-contrib
```

### **Créer une Base de Données**

```bash
# Se connecter à PostgreSQL
psql -U postgres

# Créer une base de données
CREATE DATABASE olist_ecommerce;
\c olist_ecommerce

# Exécuter le script de schéma
\i sql/schema.sql

# Quitter
\q
```

### **Charger les Données**

```bash
# Depuis le dossier du projet
psql -U postgres -d olist_ecommerce -f sql/load_data.sql
```

### **Exécuter les Requêtes d'Analyse**

```bash
psql -U postgres -d olist_ecommerce -f sql/analysis_queries.sql
```

---

## 🐍 Utilisation de Python en Ligne de Commande

### **Créer un Script Python**

Créez un fichier `analysis.py` :

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Charger les données
customers = pd.read_csv('data/raw/olist_customers_dataset.csv')
reviews = pd.read_csv('data/raw/olist_order_reviews_dataset.csv')

# Afficher les dimensions
print(f"Clients: {customers.shape}")
print(f"Avis: {reviews.shape}")

# Premiers aperçus
print("\nClients:")
print(customers.head())

print("\nAvis:")
print(reviews.head())
```

### **Exécuter le Script**

```bash
python analysis.py
```

---

## 📈 Commandes Utiles

### **Gestion de l'Environnement**

```bash
# Afficher les paquets installés
pip list

# Sauvegarder les dépendances actuelles
pip freeze > requirements.txt

# Désactiver l'environnement virtuel
deactivate
```

### **Jupyter**

```bash
# Arrêter Jupyter
Ctrl + C

# Créer un nouveau notebook
# Depuis l'interface web : New → Python 3

# Exporter un notebook
jupyter nbconvert --to html notebooks/01_data_cleaning.ipynb
jupyter nbconvert --to pdf notebooks/01_data_cleaning.ipynb
```

### **Git**

```bash
# Vérifier le statut
git status

# Ajouter les changements
git add .

# Commiter
git commit -m "Description des changements"

# Pousser vers le serveur
git push origin main
```

---

## 🔍 Dépannage

### **Problème : "command not found: python"**

**Solution :**
```bash
# Essayez python3 au lieu de python
python3 --version
python3 -m venv venv
```

### **Problème : "ModuleNotFoundError: No module named 'pandas'"**

**Solution :**
```bash
# Vérifiez que l'environnement est activé (voir "venv" en début de ligne)
# Réinstallez les dépendances
pip install -r requirements.txt
```

### **Problème : Jupyter ne démarre pas**

**Solution :**
```bash
# Réinstallez Jupyter
pip uninstall jupyter -y
pip install jupyter jupyterlab

# Lancez avec :
jupyter notebook --ip=localhost --port=8888
```

### **Problème : Port 8888 déjà utilisé**

**Solution :**
```bash
# Utiliser un port différent
jupyter notebook --port=8889
```

### **Problème : Les fichiers CSV ne se chargent pas**

**Vérifications :**
- ✅ Les fichiers sont dans `data/raw/`
- ✅ Les chemins dans le code sont corrects
- ✅ Les noms de fichiers correspondent exactement
- ✅ Les permissions d'accès sont OK

---

## 📊 Analyse des Données - Quickstart

### **Charger et Explorez les Données**

```python
import pandas as pd

# Charger les données
df_customers = pd.read_csv('data/raw/olist_customers_dataset.csv')
df_reviews = pd.read_csv('data/raw/olist_order_reviews_dataset.csv')
df_sellers = pd.read_csv('data/raw/olist_sellers_dataset.csv')

# Dimensions
print(df_customers.shape)  # Nombre de lignes et colonnes

# Colonnes
print(df_customers.columns)

# Premiers aperçus
print(df_customers.head())

# Infos
print(df_customers.info())

# Statistiques descriptives
print(df_customers.describe())
```

### **Nettoyage de Base**

```python
# Valeurs manquantes
print(df_customers.isnull().sum())

# Supprimer les doublons
df_customers = df_customers.drop_duplicates()

# Convertir les dates
df_reviews['review_creation_date'] = pd.to_datetime(df_reviews['review_creation_date'])
```

### **Visualisations Simples**

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Définir le style
sns.set_style("whitegrid")

# Distribution des notes d'avis
plt.figure(figsize=(10, 6))
df_reviews['review_score'].value_counts().sort_index().plot(kind='bar', color='skyblue')
plt.title('Distribution des Notes d\'Avis Clients')
plt.xlabel('Score')
plt.ylabel('Nombre d\'Avis')
plt.tight_layout()
plt.savefig('images/review_distribution.png', dpi=300)
plt.show()
```

---

## 📝 Documenter Votre Travail

### **Convention de Nommage pour les Notebooks**

```
01_tache_principale.ipynb
02_tache_principal.ipynb
...
```

### **Structure d'un Notebook**

```markdown
# Titre du Notebook
## Objectif
- Liste des objectifs

## Étapes
### 1. Charger les données
...

### 2. Nettoyer
...

### 3. Analyser
...

## Conclusions
- Insight 1
- Insight 2
```

### **Exporter les Résultats**

```bash
# Exporter en HTML
jupyter nbconvert --to html notebooks/01_data_cleaning.ipynb

# Exporter en PDF (nécessite xvfb-run sur Linux)
jupyter nbconvert --to pdf notebooks/01_data_cleaning.ipynb

# Exporter en Markdown
jupyter nbconvert --to markdown notebooks/01_data_cleaning.ipynb
```

---

## 🎯 Objectifs d'Analyse

Ce projet permet de répondre à plusieurs questions métier :

### **Ventes**
- 📈 Évolution mensuelle du chiffre d'affaires
- 🏆 Catégories les plus performantes
- 💰 Produits générant le plus de revenus

### **Clients**
- 🛍️ Panier moyen par client
- 👥 Comportements d'achat
- 📍 Distribution géographique

### **Logistique**
- ⏱️ Délais moyens de livraison
- 🚚 Impact des retards sur la satisfaction
- 🗺️ Performance par région

### **Satisfaction**
- ⭐ Distribution des notes
- 😞 Facteurs d'insatisfaction
- 📉 Corrélation délai/satisfaction

### **Vendeurs**
- 🏅 Top vendeurs par chiffre d'affaires
- 🌟 Vendeurs mieux notés
- 💎 Qualité de service

---

## 🔗 Ressources Utiles

### **Documentation**
- [Pandas Documentation](https://pandas.pydata.org/)
- [Matplotlib Guide](https://matplotlib.org/)
- [Seaborn Tutorial](https://seaborn.pydata.org/)
- [Jupyter Documentation](https://jupyter.org/)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)

### **Tutoriels**
- [Real Python - Pandas](https://realpython.com/learning-paths/pandas-data-science/)
- [DataCamp - Data Analysis](https://www.datacamp.com/)
- [Kaggle - Datasets & Notebooks](https://www.kaggle.com/)

### **Communautés**
- Stack Overflow - Tag: `pandas`, `jupyter`
- r/datascience
- r/MachineLearning

---

## ✅ Checklist de Démarrage

- [ ] Python 3.8+ installé
- [ ] Git configuré
- [ ] Environnement virtuel créé et activé
- [ ] Dépendances installées (`pip install -r requirements.txt`)
- [ ] Fichiers CSV placés dans `data/raw/`
- [ ] Dossiers `data/processed` et `images` créés
- [ ] Jupyter lancé avec succès
- [ ] Premier notebook exécuté
- [ ] Données chargées sans erreur

---

## 📞 Support

En cas de problème :

1. **Consultez le fichier README.md** pour les informations générales
2. **Vérifiez que toutes les étapes ont été suivies**
3. **Cherchez l'erreur exacte** dans la documentation Python/Jupyter
4. **Testez avec les exemples fournis** (copier-coller pour vérifier)
5. **Consultez Stack Overflow** avec votre message d'erreur exact

---

## 🎓 Prochaines Étapes

1. ✅ Parcourir le notebook `01_data_cleaning.ipynb`
2. ✅ Exécuter les analyses dans `02_exploratory_analysis.ipynb`
3. ✅ Créer vos propres questions métier
4. ✅ Documenter vos trouvailles
5. ✅ Partager vos insights

---

**Bonne analyse ! 🚀📊**

*Dernière mise à jour : Juin 2026*
