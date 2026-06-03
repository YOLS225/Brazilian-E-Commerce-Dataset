# 📊 Plan d'Analyse Détaillé - Olist E-Commerce

Guide complet des étapes d'analyse et du nettoyage des données pour le projet Olist.

---

## 📋 Table des matières

1. [Préparation des données](#préparation-des-données)
2. [Nettoyage des données](#nettoyage-des-données)
3. [Analyse exploratoire](#analyse-exploratoire)
4. [Analyses métier](#analyses-métier)
5. [Visualisations](#visualisations)
6. [Insights finaux](#insights-finaux)

---

## 🚀 Préparation des données

### Phase 1 : Chargement et Inspection

#### Notebook : `01_data_cleaning.ipynb`

**Objectif** : Charger les données et comprendre leur structure

**Étapes** :

1. **Charger les fichiers CSV**
   ```python
   import pandas as pd
   import numpy as np
   
   # Charger les datasets
   df_customers = pd.read_csv('data/raw/olist_customers_dataset.csv')
   df_reviews = pd.read_csv('data/raw/olist_order_reviews_dataset.csv')
   df_sellers = pd.read_csv('data/raw/olist_sellers_dataset.csv')
   ```

2. **Afficher les informations basiques**
   ```python
   # Dimensions
   print(f"Clients: {df_customers.shape}")
   print(f"Avis: {df_reviews.shape}")
   print(f"Vendeurs: {df_sellers.shape}")
   
   # Colonnes
   print(df_customers.columns.tolist())
   print(df_reviews.columns.tolist())
   print(df_sellers.columns.tolist())
   ```

3. **Premiers aperçus**
   ```python
   print(df_customers.head())
   print(df_customers.info())
   print(df_customers.describe())
   ```

4. **Diagnostiquer les valeurs manquantes**
   ```python
   # Compter les NaN par colonne
   print(df_customers.isnull().sum())
   print(df_reviews.isnull().sum())
   print(df_sellers.isnull().sum())
   
   # Pourcentage de manquants
   print((df_customers.isnull().sum() / len(df_customers) * 100).round(2))
   ```

5. **Types de données**
   ```python
   # Vérifier les types
   print(df_customers.dtypes)
   print(df_reviews.dtypes)
   print(df_sellers.dtypes)
   ```

---

## 🧹 Nettoyage des données

### Phase 2 : Gestion des anomalies

#### **2.1 Valeurs manquantes**

```python
# Identifier les stratégies de remplissage
# Stratégie 1 : Suppression si > 30% de manquants
threshold = 0.3
df_customers = df_customers.loc[:, (df_customers.isnull().sum() / len(df_customers)) < threshold]

# Stratégie 2 : Remplissage pour certaines colonnes
df_customers['missing_column'] = df_customers['missing_column'].fillna('Unknown')

# Stratégie 3 : Remplissage par médiane/moyenne (données numériques)
df_customers['numeric_col'] = df_customers['numeric_col'].fillna(df_customers['numeric_col'].median())

# Afficher le résultat
print(df_customers.isnull().sum())
```

#### **2.2 Doublons**

```python
# Détecter les doublons
print(f"Doublons détectés: {df_customers.duplicated().sum()}")

# Afficher les doublons
print(df_customers[df_customers.duplicated()])

# Supprimer les doublons
df_customers = df_customers.drop_duplicates()
print(f"Après suppression: {len(df_customers)} lignes")
```

#### **2.3 Colonnes de dates**

```python
# Convertir en datetime
df_reviews['review_creation_date'] = pd.to_datetime(df_reviews['review_creation_date'])
df_reviews['review_answer_timestamp'] = pd.to_datetime(df_reviews['review_answer_timestamp'])

# Extraire des composantes temporelles
df_reviews['review_month'] = df_reviews['review_creation_date'].dt.month
df_reviews['review_year'] = df_reviews['review_creation_date'].dt.year
df_reviews['review_dayofweek'] = df_reviews['review_creation_date'].dt.dayofweek

print(df_reviews.dtypes)
```

#### **2.4 Standardisation des formats**

```python
# Nettoyage des espaces
df_customers['customer_city'] = df_customers['customer_city'].str.strip()
df_customers['customer_state'] = df_customers['customer_state'].str.strip()

# Conversion en minuscules (si approprié)
df_customers['customer_state'] = df_customers['customer_state'].str.upper()

# Vérifier les valeurs uniques suspectes
print(df_customers['customer_state'].unique())
```

#### **2.5 Valeurs aberrantes**

```python
# Identifier les outliers (scores de reviews)
print(df_reviews['review_score'].describe())
print(df_reviews['review_score'].value_counts().sort_index())

# Filtrer les valeurs invalides
print(f"Scores invalides: {(df_reviews['review_score'] < 1) | (df_reviews['review_score'] > 5)}")

# Garder ou traiter les outliers
# Dans ce cas: les scores 1-5 sont valides
```

#### **2.6 Validation finale**

```python
# Checklist de nettoyage
print("=== RAPPORT DE NETTOYAGE ===")
print(f"✓ Clients: {len(df_customers)} lignes, {df_customers.isnull().sum().sum()} NaN restants")
print(f"✓ Avis: {len(df_reviews)} lignes, {df_reviews.isnull().sum().sum()} NaN restants")
print(f"✓ Vendeurs: {len(df_sellers)} lignes, {df_sellers.isnull().sum().sum()} NaN restants")

# Sauvegarder les données nettoyées
df_customers.to_csv('data/processed/customers_cleaned.csv', index=False)
df_reviews.to_csv('data/processed/reviews_cleaned.csv', index=False)
df_sellers.to_csv('data/processed/sellers_cleaned.csv', index=False)
print("✓ Données nettoyées sauvegardées dans data/processed/")
```

---

## 🔍 Analyse Exploratoire

### Phase 3 : Exploration EDA

#### Notebook : `02_exploratory_analysis.ipynb`

**Objectif** : Comprendre les distributions et relations entre variables

#### **3.1 Analyses univariées**

```python
# CUSTOMERS
print("=== CUSTOMERS ===")
print(f"Total de clients: {df_customers.shape[0]}")
print(f"États uniques: {df_customers['customer_state'].nunique()}")
print(f"Villes uniques: {df_customers['customer_city'].nunique()}")

# REVIEWS
print("\n=== REVIEWS ===")
print(f"Total d'avis: {df_reviews.shape[0]}")
print("\nDistribution des scores:")
print(df_reviews['review_score'].value_counts().sort_index())
print(f"Score moyen: {df_reviews['review_score'].mean():.2f}")

# SELLERS
print("\n=== SELLERS ===")
print(f"Total de vendeurs: {df_sellers.shape[0]}")
print(f"États uniques: {df_sellers['seller_state'].nunique()}")
print(f"Villes uniques: {df_sellers['seller_city'].nunique()}")
```

#### **3.2 Analyses bivariées**

```python
# Relation entre caractéristiques
import matplotlib.pyplot as plt
import seaborn as sns

# État vs nombre de clients
fig, ax = plt.subplots(figsize=(12, 6))
df_customers['customer_state'].value_counts().plot(kind='bar', ax=ax)
ax.set_title('Nombre de clients par état')
ax.set_xlabel('État')
ax.set_ylabel('Nombre de clients')
plt.tight_layout()
plt.savefig('images/customers_by_state.png', dpi=300)
plt.show()

# Distribution des notes
fig, ax = plt.subplots(figsize=(10, 6))
df_reviews['review_score'].value_counts().sort_index().plot(kind='bar', ax=ax, color='skyblue')
ax.set_title('Distribution des notes d\'avis')
ax.set_xlabel('Score')
ax.set_ylabel('Nombre d\'avis')
plt.tight_layout()
plt.savefig('images/review_score_distribution.png', dpi=300)
plt.show()
```

#### **3.3 Analyse de corrélation**

```python
# Créer une matrice de corrélation (données numériques)
numeric_cols = df_reviews[['review_score']].select_dtypes(include=[np.number])
correlation_matrix = numeric_cols.corr()

# Visualiser
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', center=0)
plt.title('Matrice de corrélation - Reviews')
plt.tight_layout()
plt.savefig('images/correlation_matrix.png', dpi=300)
plt.show()
```

---

## 📈 Analyses Métier

### Phase 4 : Questions métier importantes

#### Notebook : `03_sales_analysis.ipynb` à `06_reviews_analysis.ipynb`

---

### **Analyse 1 : Distribution des Clients**

```python
# 📍 Répartition géographique
state_customers = df_customers['customer_state'].value_counts()
print("Top 10 États avec le plus de clients:")
print(state_customers.head(10))

# Visualisation
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(15, 6))

state_customers.head(10).plot(kind='barh', ax=ax1, color='steelblue')
ax1.set_title('Top 10 États - Nombre de clients')

state_customers.plot(kind='pie', ax=ax2, autopct='%1.1f%%')
ax2.set_title('Répartition des clients par État')

plt.tight_layout()
plt.savefig('images/customer_distribution.png', dpi=300)
plt.show()
```

---

### **Analyse 2 : Performance des Vendeurs**

```python
# 🏆 Vendeurs les plus actifs
seller_counts = df_sellers['seller_state'].value_counts()
print("Top 10 États avec le plus de vendeurs:")
print(seller_counts.head(10))

# Analyse par ville
seller_cities = df_sellers['seller_city'].value_counts()
print("\nTop 15 Villes avec le plus de vendeurs:")
print(seller_cities.head(15))

# Visualisation
fig, ax = plt.subplots(figsize=(12, 6))
seller_counts.head(10).plot(kind='bar', ax=ax, color='coral')
ax.set_title('Top 10 États avec le plus de vendeurs')
ax.set_xlabel('État')
ax.set_ylabel('Nombre de vendeurs')
plt.tight_layout()
plt.savefig('images/sellers_by_state.png', dpi=300)
plt.show()
```

---

### **Analyse 3 : Satisfaction Client (Scores d'Avis)**

```python
# ⭐ Distribution des scores
score_counts = df_reviews['review_score'].value_counts().sort_index()
print("Distribution des notes d'avis:")
print(score_counts)
print(f"\nNote moyenne: {df_reviews['review_score'].mean():.2f}/5")
print(f"Médiane: {df_reviews['review_score'].median():.2f}/5")

# Clients satisfaits (4-5 étoiles) vs insatisfaits (1-3 étoiles)
satisfied = df_reviews[df_reviews['review_score'] >= 4].shape[0]
unsatisfied = df_reviews[df_reviews['review_score'] < 4].shape[0]

print(f"\nClients satisfaits (4-5 ★): {satisfied} ({satisfied/len(df_reviews)*100:.1f}%)")
print(f"Clients insatisfaits (1-3 ★): {unsatisfied} ({unsatisfied/len(df_reviews)*100:.1f}%)")

# Visualisation
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(14, 5))

score_counts.plot(kind='bar', ax=ax1, color=['#d62728', '#ff7f0e', '#ffdd57', '#90ee90', '#2ca02c'])
ax1.set_title('Distribution des Notes d\'Avis')
ax1.set_xlabel('Score')
ax1.set_ylabel('Nombre d\'avis')

satisfaction = pd.Series([unsatisfied, satisfied], index=['Insatisfaits (1-3 ★)', 'Satisfaits (4-5 ★)'])
satisfaction.plot(kind='pie', ax=ax2, autopct='%1.1f%%', colors=['#ff6b6b', '#51cf66'])
ax2.set_title('Satisfaction Client Global')

plt.tight_layout()
plt.savefig('images/customer_satisfaction.png', dpi=300)
plt.show()
```

---

### **Analyse 4 : Évolution Temporelle**

```python
# 📅 Tendances temporelles
df_reviews['month'] = df_reviews['review_creation_date'].dt.to_period('M')
reviews_by_month = df_reviews.groupby('month').size()

print("Nombre d'avis par mois:")
print(reviews_by_month)

# Visualisation
fig, ax = plt.subplots(figsize=(14, 6))
reviews_by_month.plot(ax=ax, color='steelblue', marker='o')
ax.set_title('Évolution du nombre d\'avis au fil du temps')
ax.set_xlabel('Mois')
ax.set_ylabel('Nombre d\'avis')
plt.xticks(rotation=45)
plt.tight_layout()
plt.savefig('images/reviews_timeline.png', dpi=300)
plt.show()
```

---

### **Analyse 5 : Longueur des Commentaires**

```python
# 📝 Analyse des commentaires
# Créer une colonne pour la longueur des commentaires
df_reviews['comment_length'] = df_reviews['review_comment_title'].fillna('').str.len()

print("Statistiques sur la longueur des commentaires:")
print(df_reviews['comment_length'].describe())

# Relation entre longueur et score
fig, ax = plt.subplots(figsize=(10, 6))
df_reviews.boxplot(column='comment_length', by='review_score', ax=ax)
ax.set_title('Longueur des commentaires par score d\'avis')
ax.set_xlabel('Score d\'avis')
ax.set_ylabel('Longueur du commentaire')
plt.suptitle('')  # Supprimer le titre auto
plt.tight_layout()
plt.savefig('images/comment_length_by_score.png', dpi=300)
plt.show()

# Pourcentage d'avis avec commentaires
with_comments = (df_reviews['comment_length'] > 0).sum()
print(f"\n{with_comments} avis avec commentaires ({with_comments/len(df_reviews)*100:.1f}%)")
```

---

### **Analyse 6 : Analyse par Scores**

```python
# 🔍 Creuser dans chaque score
for score in sorted(df_reviews['review_score'].unique()):
    count = (df_reviews['review_score'] == score).sum()
    percent = count / len(df_reviews) * 100
    print(f"Score {score} ★: {count} avis ({percent:.1f}%)")
```

---

## 📊 Visualisations

### Phase 5 : Créer des dashboards visuels

```python
# Dashboard complet
fig = plt.figure(figsize=(16, 12))

# Subplot 1: Distribution des scores
ax1 = plt.subplot(2, 3, 1)
df_reviews['review_score'].value_counts().sort_index().plot(kind='bar', ax=ax1, color='skyblue')
ax1.set_title('Distribution des Notes')
ax1.set_xlabel('Score')
ax1.set_ylabel('Compte')

# Subplot 2: Top États Clients
ax2 = plt.subplot(2, 3, 2)
df_customers['customer_state'].value_counts().head(10).plot(kind='barh', ax=ax2, color='coral')
ax2.set_title('Top 10 États - Clients')

# Subplot 3: Top États Vendeurs
ax3 = plt.subplot(2, 3, 3)
df_sellers['seller_state'].value_counts().head(10).plot(kind='barh', ax=ax3, color='lightgreen')
ax3.set_title('Top 10 États - Vendeurs')

# Subplot 4: Satisfaction
ax4 = plt.subplot(2, 3, 4)
satisfaction_data = pd.Series([
    (df_reviews['review_score'] < 3).sum(),
    ((df_reviews['review_score'] >= 3) & (df_reviews['review_score'] < 4)).sum(),
    ((df_reviews['review_score'] >= 4)).sum()
], index=['Bas (1-2)', 'Moyen (3)', 'Haut (4-5)'])
satisfaction_data.plot(kind='pie', ax=ax4, autopct='%1.1f%%')
ax4.set_title('Segmentation Satisfaction')

# Subplot 5: Tendance temporelle
ax5 = plt.subplot(2, 3, 5)
df_reviews['review_creation_date'].dt.to_period('M').value_counts().sort_index().plot(ax=ax5, color='purple')
ax5.set_title('Évolution des Avis dans le Temps')
ax5.set_xlabel('Période')
ax5.set_ylabel('Nombre d\'avis')
plt.setp(ax5.xaxis.get_majorticklabels(), rotation=45)

# Subplot 6: Statistiques
ax6 = plt.subplot(2, 3, 6)
ax6.axis('off')
stats_text = f"""
STATISTIQUES CLÉS

📊 Données
• Clients: {len(df_customers):,}
• Avis: {len(df_reviews):,}
• Vendeurs: {len(df_sellers):,}

⭐ Satisfaction
• Note moyenne: {df_reviews['review_score'].mean():.2f}/5
• % Satisfaits: {(df_reviews['review_score'] >= 4).sum()/len(df_reviews)*100:.1f}%

📍 Géographie
• États uniques: {df_customers['customer_state'].nunique()}
• Villes uniques: {df_customers['customer_city'].nunique()}
"""
ax6.text(0.1, 0.5, stats_text, fontsize=11, family='monospace', verticalalignment='center')

plt.tight_layout()
plt.savefig('images/dashboard_overview.png', dpi=300, bbox_inches='tight')
plt.show()
```

---

## 💡 Insights Finaux

### Phase 6 : Générer des conclusions

#### Notebook : `Synthesis.ipynb`

```python
# RÉSUMÉ ANALYTIQUE

print("""
╔════════════════════════════════════════════════════════╗
║          RAPPORT D'ANALYSE FINALE - OLIST              ║
╚════════════════════════════════════════════════════════╝

1. SATISFACTION CLIENT ⭐
   ✓ Score moyen: {:.2f}/5
   ✓ {:.1f}% des clients sont satisfaits (4-5 étoiles)
   ✓ Distribution très positive (skewness vers les notes élevées)

2. RÉPARTITION GÉOGRAPHIQUE 📍
   ✓ {:.0f} états couverts
   ✓ {:.0f} villes différentes
   ✓ Les clients se concentrent dans les états du SE/S

3. BASE DE VENDEURS 🏪
   ✓ {:.0f} vendeurs actifs
   ✓ Distribution peu uniforme (concentration régionale)
   ✓ Opportunités d'expansion dans certaines régions

4. TENDANCES TEMPORELLES 📈
   ✓ Augmentation progressive du nombre d'avis
   ✓ Saisonnalité possible (à investiguer)
   ✓ Base de données en croissance

5. QUALITÉ DES DONNÉES 📊
   ✓ Complétude: {:.1f}%
   ✓ Doublons: Supprimés
   ✓ Prête pour analyses avancées

PROCHAINES ACTIONS 🎯
→ Analyse de corrélation avancée
→ Modélisation prédictive
→ Segmentation client (RFM)
→ Détection d'anomalies
""".format(
    df_reviews['review_score'].mean(),
    (df_reviews['review_score'] >= 4).sum()/len(df_reviews)*100,
    df_customers['customer_state'].nunique(),
    df_customers['customer_city'].nunique(),
    len(df_sellers),
    (1 - df_customers.isnull().sum().sum() / (len(df_customers) * len(df_customers.columns))) * 100
))
```

---

## 📝 Checkpoint après chaque phase

```python
# Après CHAQUE notebook, exécutez:

# Sauvegarder les données intermédiaires
df_processed.to_csv(f'data/processed/checkpoint_{phase_number}.csv', index=False)

# Documenter les étapes
with open('reports/analysis_log.txt', 'a') as f:
    f.write(f"\n✓ Phase {phase_number}: Complétée le {pd.Timestamp.now()}")

print(f"✅ Checkpoint {phase_number} sauvegardé")
```

---

## 🎯 Résumé des Phases

| Phase | Notebook | Objectif | Output |
|-------|----------|----------|--------|
| 1 | 01_data_cleaning | Charger & nettoyer | `data/processed/*_cleaned.csv` |
| 2 | 02_exploratory_analysis | Explorer distributions | Statistiques descriptives |
| 3 | 03_sales_analysis | Analyser ventes | Graphiques ventes |
| 4 | 04_customer_analysis | Profiler clients | Segmentation clients |
| 5 | 05_delivery_analysis | Analyser logistique | Métriques logistiques |
| 6 | 06_reviews_analysis | Analyser satisfaction | Insights satisfaction |

---

## 📚 Ressources Python

```python
# Import standards pour tous les notebooks
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
from datetime import datetime
import warnings
warnings.filterwarnings('ignore')

# Configuration
pd.set_option('display.max_columns', None)
plt.style.use('seaborn-v0_8-darkgrid')
sns.set_palette("husl")
```

---

**Bonne analyse ! 🚀📊**

*Commencez par le Notebook 01 !*
