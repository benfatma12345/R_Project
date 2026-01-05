#  Analyse de l’Indicateur ODD 8.8.1  
## Accidents du Travail, Genre et Migration (2014–2024)

**Projet d’analyse des Objectifs de Développement Durable (ODD)**  
 **Auteur** : Wafa Ben Fatma  
**Période étudiée** : 2014 – 2024  
**Source des données** : OIT (ILOSTAT) & Nations Unies  

---

##  Contexte

L’**indicateur ODD 8.8.1** mesure le **taux d’accidents du travail non mortels pour 100 000 travailleurs**.  
Cet indicateur est essentiel pour évaluer les conditions de travail, la sécurité professionnelle et les inégalités sociales.

Ce projet analyse cet indicateur selon trois dimensions majeures :
-  **Genre**
-  **Statut migratoire**
-  **Évolution temporelle (2014–2024)**

---

##  Objectifs du Projet

- Identifier les **disparités de genre** dans les accidents du travail
- Évaluer l’impact du **statut migratoire**
- Analyser les **tendances temporelles** et l’effet du COVID-19
- Comparer les **différences géographiques entre pays**
- Fournir des **recommandations basées sur les données**

---

##  Données Utilisées

| Caractéristique | Détails |
|-----------------|--------|
| Période | 2014–2024 |
| Pays | 84 |
| Observations | 1 857 |
| Indicateur | ODD 8.8.1 |
| Source | OIT / Nations Unies |

---

##  Méthodologie

###  Prétraitement des données
- Standardisation des variables
- Conversion des types (numérique / catégoriel)
- Suppression des doublons
- Traitement des valeurs manquantes

###  Analyses réalisées
- Statistiques descriptives
- Analyse comparative par **sexe**
- Analyse par **statut migratoire**
- Analyse temporelle (2014–2024)
- Analyse géographique (Top 10 pays)
- Tests statistiques :
  - ANOVA
  - Test post-hoc de Tukey

###  Outils
- **R** (tidyverse, ggplot2, kableExtra)
- **Quarto** pour la génération du rapport HTML
- **Git & GitHub** pour le versionnement

---

##  Principaux Résultats

###  Disparités de Genre
- Les **hommes** présentent un taux d’accidents **~48 % plus élevé** que les femmes
- Différence statistiquement significative (p < 0.001)

###  Statut Migratoire
- Les **travailleurs migrants** sont plus exposés aux accidents
- Différence significative (ANOVA, p < 0.05)

###  Évolution Temporelle
- Stabilité relative entre 2014 et 2019
- **Chute marquée en 2020** (effet COVID-19)
- **Pic atypique en 2023** (à investiguer)
- Retour à la normale en 2024

###  Géographie
- Forte hétérogénéité entre pays
- **Afrique du Sud** en tête des taux d’accidents
- Amérique Latine et Europe fortement représentées dans le Top 10

---

## Structure du Projet

```bash
 Projet_ODD_8_8_1
│
├──  README.md
├── rapport.qmd
├──  methodologie.qmd
│
├──  notebooks
│   └── Projet_R.ipynb
│
├── output
│   ├──  figures
│   ├──  tableaux
│   └── resultats_analyses_SDG.xlsx
│
└──  data
    └── data_clean.csv
