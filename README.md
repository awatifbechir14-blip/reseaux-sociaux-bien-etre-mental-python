# Réseaux sociaux et bien-être mental — analyse en Python

Projet de **data science en Python** réalisé en binôme dans le cadre du Master BIDABI (Université Sorbonne Paris Nord) par **Awatif Bechir Youssouf** et **Nabiha Mahfooz**.

> **Problématique :** dans quelle mesure l'intensité d'utilisation et les comportements liés aux réseaux sociaux sont-ils associés au bien-être mental, et certains profils sont-ils plus vulnérables que d'autres ?

Le temps passé sur les réseaux est-il le vrai problème, ou plutôt la façon de les utiliser ?

## Les données

- Enquête **Social Media and Mental Health** (Kaggle, auteur : souvikahmed071), **481 répondants**.
- Le fichier de données n'est pas versionné ici (voir [`data/README.md`](data/README.md)).

## Démarche

| Étape | Contenu |
|---|---|
| Préparation | Renommage des colonnes, nettoyage de la variable genre, recodage du temps d'écran en numérique, décomposition des plateformes, scores composites |
| Exploration | Statistiques descriptives et visualisations |
| Comportements à risque | Corrélations entre les comportements d'usage, les scores de mal-être et le temps d'écran |
| Segmentation | Normalisation (`StandardScaler`), choix du nombre de groupes puis `KMeans` : 3 profils |
| Modélisation | Régression logistique pour prédire les personnes « à risque » |

## Principaux résultats

D'après le notebook :

- **3 profils** identifiés : les *Hyperconnectés* (176 répondants, temps d'écran le plus élevé), les *Vulnérables silencieux* (146, temps d'écran modéré mais score de dépression le plus élevé, 3,72 sur 5) et les *Équilibrés* (159, scores les plus faibles).
- **157 répondants sur 481 (32,6 %)** sont classés « à risque » (score supérieur à 3,5).
- La **régression logistique** atteint **89,7 %** de précision sur 97 répondants de test (384 en entraînement).
- Les comportements (usage sans but, comparaison sociale, recherche de validation) sont plus liés au mal-être que le seul temps d'écran.

**Limites :** données auto-déclarées, petit échantillon majoritairement étudiant, corrélations sans causalité, pas de suivi dans le temps.

## L'équipe

| Nom | Contribution |
|---|---|
| **Awatif Bechir Youssouf** | Préparation des données, nettoyage, statistiques descriptives et exploration visuelle |
| **Nabiha Mahfooz** | Analyse des comportements à risque, segmentation et modélisation |

## Structure du dépôt

```
.
├── notebooks/
│   └── projet_reseaux_sociaux_bien_etre_mental.ipynb
├── data/
│   └── README.md
└── README.md
```

## Outils

`Python` · `pandas` · `matplotlib` · `seaborn` · `scikit-learn` (`KMeans`, régression logistique)
