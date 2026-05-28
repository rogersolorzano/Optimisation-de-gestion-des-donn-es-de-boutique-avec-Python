# Optimisation de la gestion des données d'une boutique avec Python

## Description
Ce projet vise à améliorer la gestion des données d'une boutique en utilisant Python pour automatiser et optimiser les processus de traitement, analyse et reporting des données commerciales.

## Objectifs
Collecter et nettoyer les données de ventes, produits et clients.
Automatiser les calculs clés (stocks, chiffres d’affaires, rotations).
Visualiser les tendances commerciales pour faciliter la prise de décision.
Générer des rapports synthétiques accessibles.

## Instructions pour reproduire l’analyse
Cloner ce dépôt et installer les dépendances via pip install -r requirements.txt.
Charger les fichiers de données disponibles dans le dossier /data.
Exécuter les notebooks Python présents dans /notebooks pour suivre les étapes d’optimisation et visualisation.
Consulter les fichiers générés dans /reports pour les synthèses des analyses.

## Outils utilisés
Python 3.x avec bibliothèques : pandas, numpy, matplotlib, seaborn.
Jupyter Notebook pour un travail interactif.
Git pour le versionnage du code.

## Résultats techniques
Scripts Python modulaires et commentés permettant automatisation et nettoyage des données.
Visualisations graphiques illustrant les performances et tendances commerciales.
Rapports synthétiques générés automatiquement pour le suivi de la boutique.
Amélioration de la rapidité et fiabilité du traitement des données.

## Exemple
```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Chargement des données ventes et stocks
ventes = pd.read_csv('data/ventes.csv')
stocks = pd.read_csv('data/stocks.csv')

# Consolidation : calcul du chiffre d'affaires par produit
ventes['chiffre_affaires'] = ventes['quantite'] * ventes['prix_unitaire']
ca_par_produit = ventes.groupby('id_produit')['chiffre_affaires'].sum().reset_index()

print("Chiffre d'affaires par produit :")
print(ca_par_produit)

# Visualisation : évolution des stocks par catégorie
plt.figure(figsize=(10,6))
sns.barplot(data=stocks, x='categorie', y='quantite_stock', palette='viridis')
plt.title("Quantité en stock par catégorie")
plt.xlabel("Catégorie de produit")
plt.ylabel("Quantité en stock")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```
### Explications :

On charge les données ventes et stocks depuis des fichiers CSV.
Pour les ventes, on calcule un chiffre d’affaires par ligne, puis on regroupe par produit pour obtenir le total.
Pour les stocks, on crée un graphique à barres représentant la quantité disponible par catégorie de produit.
Ce type de script permet d’automatiser les calculs essentiels et de visualiser rapidement l’état des stocks, aidant à la gestion optimisée.
