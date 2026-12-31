# Évaluation comparative de taggers statistiques pour l'étiquetage morpho-syntaxique (POS tagging) : HMM contre CRF

> **English summary.** This project compares two Hidden Markov Models (HMM) and two Conditional Random Fields (CRF), plus two baselines, for part-of-speech tagging. Models are trained on the NLTK Penn Treebank sample (80/10/10 sentence-level split, 12-tag universal tagset) and evaluated on held-out Penn Treebank sentences and, without retraining, on the Brown corpus. The best CRF (lexical, affix and contextual features) reaches **97.26 %** test accuracy and **89.96 %** on unknown words, versus **95.87 %** and **82.97 %** for the best HMM (word signatures). The gap is statistically significant (paired bootstrap and McNemar tests). On Brown, accuracy falls to 90.26 % (CRF) and 89.19 % (HMM); neutralising annotation differences between the two corpora recovers about half of the loss without changing the ranking.

Projet de cours en Traitement Automatique du Langage Naturel (NLP), M.Sc. Statistique et Science des Données, Vishwakarma University (Pune, Inde), année universitaire 2026-27.

## Question de recherche

Un tagger CRF riche en attributs est-il plus performant qu'un HMM, dans le domaine d'entraînement et hors domaine, et quels facteurs expliquent la différence ?

## Résultats clés

| Modèle | Test PTB | Mots inconnus (PTB) | Brown | Brown, conventions alignées |
|---|---|---|---|---|
| Tag le plus fréquent par mot | 93,56 % | 53,42 % | 85,51 % | 89,11 % |
| HMM-A (un seul symbole UNK) | 94,15 % | 60,12 % | 86,32 % | 89,83 % |
| HMM-B (signatures de mots) | 95,87 % | 82,97 % | 89,19 % | 92,69 % |
| CRF-word (attributs du mot) | 96,68 % | 86,32 % | 89,67 % | 93,31 % |
| **CRF-full (mot et contexte)** | **97,26 %** | **89,96 %** | **90,26 %** | **93,90 %** |

- **CRF-full contre HMM-B :** +1,39 point sur le test PTB (IC à 95 % : 0,96 à 1,81), soit 34 % d'erreurs en moins. Toutes les différences entre systèmes consécutifs sont significatives (bootstrap par paires et test exact de McNemar).
- **Le traitement des mots inconnus compte autant que le choix du modèle :** passer de HMM-A à HMM-B (signatures de mots) apporte +1,72 point sur le test et +2,87 points sur Brown.
- **Perte hors domaine :** tous les systèmes perdent entre 6,7 et 8,1 points sur Brown. Environ la moitié de cette perte vient de conventions d'annotation différentes entre les deux corpus (par exemple les déterminants possessifs et le mot *to*), pas du modèle. Le classement des systèmes ne change pas.
- **Erreurs restantes :** surtout des confusions entre noms, verbes et adjectifs, et des mots dont l'étiquette dépend du contexte (par exemple *that*).

## Figures

![Distribution des étiquettes](figures/01_distribution_etiquettes.png)
*Distribution des 12 étiquettes universelles dans les jeux d'entraînement, de développement, de test et dans Brown.*

![Matrices de confusion](figures/02_matrices_confusion_ptb.png)
*Erreurs de HMM-B (386) et de CRF-full (256) sur le jeu de test PTB.*

![Comparaison des exactitudes](figures/04_comparaison_exactitude.png)
*Exactitude des cinq systèmes sur le test PTB, sur Brown et sur Brown avec conventions alignées.*

![Effet des règles de conventions](figures/03_exactitude_brown_regles.png)
*Exactitude sur Brown lorsque les cinq règles d'alignement des conventions sont ajoutées une à une.*

## Données

Les deux corpus sont téléchargés automatiquement via NLTK :
- **Penn Treebank (échantillon NLTK)** : 3 914 phrases du Wall Street Journal, utilisées pour l'entraînement, le développement et le test (80/10/10, graine 42).
- **Corpus de Brown** : 57 340 phrases, utilisé uniquement pour l'évaluation hors domaine, sans réentraînement.

Les étiquettes des deux corpus sont ramenées au même jeu de 12 catégories universelles (Petrov et al., 2012).

## Méthodologie

1. **Préparation :** suppression des éléments vides (`-NONE-`), correspondance vers les étiquettes universelles, découpage par phrases, construction du vocabulaire sur l'entraînement uniquement.
2. **Six systèmes :** tag majoritaire, tag le plus fréquent par mot, HMM-A, HMM-B (bigramme, Viterbi, lissage additif), CRF-word et CRF-full (chaîne linéaire, régularisation L1 et L2, `sklearn-crfsuite`).
3. **Hyperparamètres :** choisis sur le jeu de développement uniquement. Le test PTB et Brown sont utilisés une seule fois.
4. **Évaluation :** exactitude globale, sur mots connus et inconnus, précision, rappel et F1 par étiquette, macro-F1.
5. **Validation statistique :** bootstrap par phrases (5 000 rééchantillonnages) et test exact de McNemar.
6. **Analyse des erreurs :** matrices de confusion, mots ambigus, et analyse de sensibilité sur Brown avec règles d'alignement des conventions.

## Limites

- Échantillon de petite taille (75 688 jetons d'entraînement) et un seul découpage aléatoire.
- Jeu d'étiquettes grossier (12 catégories), qui masque des distinctions du jeu Penn original.
- L'alignement des conventions sur Brown est une analyse de sensibilité a posteriori, pas une ré-annotation.
- Plan d'expériences par ablations successives : l'effet propre de l'apprentissage discriminant ne peut pas être isolé de celui des attributs plus riches.
- Pas de modèles neuronaux ni d'adaptation de domaine.

## Structure du dépôt

```
POS-Tagging-HMM-vs-CRF/
├── README.md
├── requirements.txt
├── notebooks/
│   └── POS_Tagging_HMM_vs_CRF.ipynb
└── figures/
    ├── 01_distribution_etiquettes.png
    ├── 02_matrices_confusion_ptb.png
    ├── 03_exactitude_brown_regles.png
    └── 04_comparaison_exactitude.png
```

## Reproduction

1. Ouvrir le notebook dans Google Colab (le bouton « Open in Colab » en haut du notebook sur GitHub).
2. Exécuter les cellules dans l'ordre : préparation des données, baselines et HMM, CRF, évaluation finale, tests statistiques, analyse des erreurs.
3. Installation locale des dépendances :

```bash
pip install -r requirements.txt
```

Les graines aléatoires sont fixées (42). De petites différences numériques sont possibles selon les versions des bibliothèques.

## Encadrement

- **Auteur :** Gountante Douti, M.Sc. Statistique et Science des Données
- **Encadrant :** Dr. Sanjay Kumar Pal, Département de Mathématiques et Statistique, Faculté des Sciences et Technologie, Vishwakarma University, Pune

## Références principales

- Marcus, Santorini et Marcinkiewicz (1993). *Building a Large Annotated Corpus of English: The Penn Treebank.*
- Lafferty, McCallum et Pereira (2001). *Conditional Random Fields.*
- Brants (2000). *TnT: A Statistical Part-of-Speech Tagger.*
- Toutanova et al. (2003). *Feature-Rich Part-of-Speech Tagging with a Cyclic Dependency Network.*
- Petrov, Das et McDonald (2012). *A Universal Part-of-Speech Tagset.*
- Francis et Kučera (1979). *Manual of Information to Accompany a Standard Corpus of Present-Day Edited American English* (corpus de Brown).

## Auteur

**Gountante Douti** · [LinkedIn](https://www.linkedin.com/in/gountante-douti)
