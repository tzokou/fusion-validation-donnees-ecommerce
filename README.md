# Fusion et validation de données e-commerce

Projet de **data preparation / data quality** visant à fusionner des données clients
et des données de commandes issues de sources hétérogènes afin d’analyser la relation
entre le profil client et le montant total de ses achats.

---

## 🎯 Contexte business

Les entreprises e-commerce exploitent souvent des données provenant de systèmes
différents (commandes, marketing, CRM). Avant toute analyse ou modélisation, ces
données doivent être **nettoyées, harmonisées et validées** afin de garantir leur
fiabilité.

Ce projet simule un cas réel de préparation de données pour l’analyse décisionnelle.

---

## 🧩 Problématique

Comment fusionner des données issues de fichiers de formats différents
(CSV et JSON) tout en garantissant :
- la cohérence des identifiants clients ;
- l’absence de doublons ;
- la validité des montants financiers ;
- la qualité globale des données finales ?

---

## 📊 Données utilisées

- **orders.csv**
  - commandes journalières
  - identifiant client (`customer_id`)
  - dates de commande
  - montants des achats

- **customers.json**
  - informations clients
  - identifiant client (`customer_id`)
  - profil et segment client

---

## 🔍 Démarche de traitement

Le projet suit une démarche rigoureuse de préparation des données :

1. **Importation des données**
   - lecture des fichiers CSV et JSON
   - vérification des structures et types

2. **Nettoyage et harmonisation**
   - gestion des valeurs manquantes
   - correction des formats de dates
   - suppression des doublons
   - contrôle des montants négatifs ou incohérents

3. **Fusion des données**
   - jointure interne sur `customer_id`
   - conservation des enregistrements cohérents

4. **Validation finale**
   - absence de doublons
   - absence de valeurs manquantes critiques
   - cohérence des valeurs numériques

5. **Export des données**
   - tri par `customer_id` puis `date_order`
   - sauvegarde du fichier final `orders_customers_fusion.csv` (sans index)

---

## 📈 Résultat principal

- Un jeu de données propre, cohérent et prêt à être utilisé pour :
  - l’analyse du comportement client ;
  - le calcul des revenus par segment ;
  - des projets de BI ou de machine learning.

---

## 🛠️ Technologies utilisées

- Python
- pandas
- json
- numpy
- Jupyter Notebook

---

## 📁 Livrables

- 📘 Notebook Python documenté
- 📄 Fichiers sources (`orders.csv`, `customers.json`)
- 📄 Fichier final validé (`orders_customers_fusion.csv`)
- 📝 Documentation GitHub

---

## 👤 Auteur

**Thierry Pascal Zokou Tchokonthe**  
Étudiant en **Sciences des données appliquées**

GitHub : https://github.com/tzokou

---

## 🚀 Valeur ajoutée

Ce projet démontre la capacité à :
- gérer des données multi-sources ;
- appliquer des règles de qualité des données ;
- produire un dataset fiable pour l’analyse ;
- répondre à des problématiques concrètes de data engineering et de data analysis.
