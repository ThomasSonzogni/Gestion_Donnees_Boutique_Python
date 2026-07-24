# 🛒 Optimiser la gestion des données d'une boutique avec Python

> Rapprochement et fiabilisation des données commerciales d'une boutique, analyse du chiffre d'affaires et détection des anomalies de prix.

**Auteur :** Thomas Sonzogni · Data Analyst

---

## 📌 Contexte


Une boutique gère ses données commerciales dans plusieurs systèmes qui ne communiquent pas entre eux : l'outil de gestion interne d'un côté, la plateforme de vente en ligne de l'autre. Résultat, personne ne dispose d'une vue unifiée et fiable du catalogue et des ventes.

La mission consiste à **réconcilier ces sources en un référentiel unique**, puis à exploiter cette base consolidée pour répondre à deux besoins métier :

1. **Mesurer l'activité** — chiffre d'affaires par produit, poids de chaque référence dans le total, identification des produits moteurs.
2. **Fiabiliser le catalogue** — repérer les prix aberrants susceptibles de traduire une erreur de saisie ou une incohérence entre systèmes.

> ℹ️ Projet réalisé dans un cadre de formation, sur un jeu de données d'entreprise fictif.

---

## 🗂️ Structure du dépôt

| Fichier / dossier | Rôle |
|---|---|
| `Optimiser_la_gestion_des_donnees_dune_boutique_avec_python_sonzogni_thomas/` | Dossier de livraison : notebook d'analyse et livrables associés |
| `data/` | Jeux de données sources |

---

## 🔬 Démarche

### 1. Exploration des sources
Inventaire des fichiers disponibles, contrôle des formats, des types et des clés d'identification propres à chaque système. Cette étape conditionne tout le reste : sans clé de jointure fiable, aucun rapprochement n'est possible.

### 2. Rapprochement des données
Fusion des différentes sources en un référentiel unique. Le point d'attention porte sur le **type de jointure** retenu et sur le traitement des lignes non appariées — les produits présents dans un système mais absents de l'autre sont eux-mêmes une information à documenter plutôt qu'un déchet à supprimer.

### 3. Contrôle qualité
Vérification des doublons, des valeurs manquantes et de la cohérence des volumes après jointure. Le nombre de lignes attendu est contrôlé à chaque étape pour éviter les duplications silencieuses.

### 4. Analyse du chiffre d'affaires
Calcul du CA par produit (prix × quantités vendues) puis du CA total, classement des références et mesure de la contribution de chacune au résultat global.

### 5. Détection des valeurs aberrantes
Analyse de la distribution des prix et identification des outliers par plusieurs approches complémentaires :

| Méthode | Principe |
|---|---|
| **Boîte à moustaches** | Repérage visuel des points hors des moustaches |
| **Écart interquartile (IQR)** | Seuils à Q1 − 1,5×IQR et Q3 + 1,5×IQR |
| **Z-score** | Écart à la moyenne exprimé en nombre d'écarts-types |

Croiser les méthodes évite de conclure sur un seul critère : un prix élevé n'est pas nécessairement une erreur, et l'analyse se termine par une lecture métier de chaque cas signalé.

---

## 🚀 Utilisation

```bash
git clone https://github.com/ThomasSonzogni/Gestion_Donnees_Boutique_Python.git
cd Gestion_Donnees_Boutique_Python

pip install pandas numpy matplotlib seaborn scipy openpyxl jupyter

jupyter notebook
```

Ouvrir ensuite le notebook situé dans le dossier de livraison.

---

## 🛠️ Stack technique

`Python` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `SciPy` · `Jupyter`

---

## 🎯 Compétences mobilisées

- Rapprochement de données issues de systèmes hétérogènes
- Maîtrise des jointures et contrôle de l'intégrité après fusion
- Nettoyage et contrôle qualité d'un jeu de données
- Analyse du chiffre d'affaires et calcul d'indicateurs commerciaux
- Détection de valeurs aberrantes par méthodes statistiques croisées
- Data visualization et restitution des constats

---

## 📬 Contact

**Thomas Sonzogni** — Data Analyst
📧 thomas.paul.sonzogni@gmail.com
🌐 [Site professionnel](https://thomassonzogni.github.io/thomas_sonzogni_github.io/index.html)
🐙 [GitHub](https://github.com/ThomasSonzogni)
