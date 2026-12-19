# Prévision des arrivées de touristes internationaux en Inde par lissage exponentiel de Holt-Winters (2015-2024)

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![statsmodels](https://img.shields.io/badge/statsmodels-Holt--Winters-4B8BBE)](https://www.statsmodels.org/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jeremydouti2-hub/Data-Science-Projects/blob/main/01-Forecasting-Tourist-Arrivals-India/notebooks/Holt_Winters_Tourist_Arrivals_India.ipynb)

Projet de recherche mineur (S.Y. M.Sc. Statistique et Science des Données, Vishwakarma University, Pune) : prévision des **arrivées mensuelles de touristes internationaux (ITA) en Inde** à partir d'une série officielle de 120 mois, couvrant la croissance d'avant 2020, l'effondrement lié au COVID-19 et la reprise.

> **English summary.** Monthly International Tourist Arrivals (ITA) to India, Jan 2015 - Dec 2024 (120 observations, consolidated from five Ministry of Tourism publications). Additive and multiplicative Holt-Winters models are compared on a chronological hold-out (train 2015-2022, test 2023-2024). The multiplicative model wins (test MAPE 8.24 % vs 8.74 %); excluding the COVID-19 period raises MAPE to 15.84 %. Residuals show no autocorrelation but are non-normal, so the prediction intervals are approximate. Forecasts for 2025-2026 are provided. The code is in the notebook; the write-up is in French below.

---

## Résultats clés

| Indicateur | Valeur |
|---|---|
| Données | 120 observations mensuelles, janv. 2015 - déc. 2024 |
| Modèle retenu | Holt-Winters à tendance additive et saisonnalité **multiplicative** (période 12) |
| Erreur sur le test (2023-2024) | **MAE 136 695** ; **RMSE 162 813** ; **MAPE 8,24 %** |
| Modèle additif (comparaison) | MAE 150 553 ; RMSE 186 080 ; MAPE 8,74 % |
| Sans la période COVID-19 (sensibilité) | MAPE 15,84 % |
| Prévision de décembre 2026 | 2 402 842 arrivées (environ +11 % par rapport à décembre 2024) |

![Prévisions et observations sur la période de test](figures/04_previsions_vs_observations_test.png)

---

## 1. Contexte et objectifs

Le tourisme international est une source de recettes en devises et d'emplois, et ses services sont périssables (une chambre ou un siège d'avion non occupé est une perte sèche). Prévoir les arrivées aide donc à dimensionner les capacités. En Inde, les arrivées suivent une saisonnalité marquée, puis ont été bouleversées en 2020 : selon les données utilisées, les arrivées annuelles passent d'environ 17,9 millions en 2019 à environ 6,3 millions en 2020 (environ -65 %), avec un minimum mensuel de 3 053 arrivées en avril 2020.

Objectifs :

1. Décrire la tendance et la saisonnalité mensuelle de 2015 à 2024, y compris la rupture COVID-19 et la reprise.
2. Estimer et comparer les modèles de Holt-Winters additif et multiplicatif.
3. Évaluer la précision hors échantillon (MAE, RMSE, MAPE) sur une période de test chronologique.
4. Mesurer la sensibilité des résultats au traitement de la période COVID-19, valider le modèle par les résidus et produire des prévisions mensuelles pour 2025-2026.

## 2. Données

- **Variable** : ITA (*International Tourist Arrivals*), égale aux arrivées de touristes étrangers (FTA) plus les arrivées de non-résidents indiens (NRI), selon la classification du Ministry of Tourism.
- **Source** : publications officielles du Ministry of Tourism, Government of India, dont les chiffres proviennent du Bureau of Immigration.
- **Construction** : aucune publication ne couvre seule 2015-2024. La série a été consolidée à partir de cinq rapports, puis les années présentes dans plusieurs rapports (2019 à 2023) ont été recoupées : les valeurs mensuelles se recouvrent à l'identique.

| Période | Rapport source |
|---|---|
| 2015-2017 | Tourism Statistics 2018 |
| 2018-2020 | India Tourism Statistics 2020 |
| 2020-2022 | India Tourism Statistics 2023 |
| 2021-2023 | India Tourism Statistics 2023 |
| 2019, 2023-2024 | India Tourism Statistics 2024/2025 |

- **Statistiques descriptives** : moyenne 1 215 651 ; écart type 456 356 ; médiane 1 287 424 ; minimum 3 053 ; maximum 2 164 219 (décembre 2024). Aucune valeur manquante.

Le fichier de données consolidé est dans [`data/`](data/).

![Série mensuelle des arrivées, 2015-2024](figures/01_serie_brute.png)

## 3. Méthodologie

1. **Préparation** : index temporel mensuel (`MS`), contrôle de l'ordre chronologique et des valeurs manquantes.
2. **Analyse exploratoire** : série brute, moyenne par mois, boîtes à moustaches par mois, superposition des années.
3. **Décomposition** (`seasonal_decompose`, période 12) : schémas additif et multiplicatif. Le schéma multiplicatif est retenu car l'amplitude saisonnière évolue avec le niveau de la série.
4. **Découpage chronologique** : apprentissage janv. 2015 - déc. 2022 (96 mois, 8 cycles saisonniers) ; test janv. 2023 - déc. 2024 (24 mois). La période post-COVID sert de validation. Le choc COVID-19 reste dans l'échantillon d'apprentissage.
5. **Modèles** : `ExponentialSmoothing` de statsmodels, tendance additive, saisonnalité additive ou multiplicative, `seasonal_periods=12`, valeurs initiales estimées, paramètres α, β, γ optimisés par minimisation de la somme des carrés des erreurs.
6. **Évaluation** : AIC/BIC en échantillon, puis MAE, RMSE et MAPE sur le test. Le MAPE est lu avec l'échelle de Lewis (1982) : inférieur à 10 %, très précis.
7. **Sensibilité au COVID-19** : ré-estimation sur une série sans les 24 mois de janv. 2020 à déc. 2021 (retrait d'un multiple de 12 mois pour conserver la phase saisonnière), testée sur les mêmes 24 mois (2023-2024).
8. **Diagnostics des résidus** : ACF/PACF, test de Ljung-Box (indépendance), test de Shapiro-Wilk, histogramme et Q-Q plot (normalité).
9. **Prévision finale** : ré-estimation du modèle retenu sur les 120 mois, prévision de janv. 2025 à déc. 2026, intervalle à 95 % approché par ±1,96 fois l'écart type des résidus. Un intervalle par bootstrap des résidus (1 000 simulations) a été testé en contrôle.

![Décomposition multiplicative](figures/03_decomposition_multiplicative.png)

## 4. Résultats

### 4.1 Saisonnalité

Les arrivées culminent en décembre et janvier, et sont les plus basses autour d'avril-mai et de septembre.

![Moyenne des arrivées par mois](figures/02_saisonnalite_mensuelle.png)

### 4.2 Estimation et comparaison des modèles

Pour les deux spécifications, l'optimisation aboutit à **α = 1, β = 0, γ = 0** (voir les limites ci-dessous).

| | Additif | Multiplicatif |
|---|---|---|
| AIC (apprentissage) | 2 321,39 | **2 309,41** |
| BIC (apprentissage) | 2 362,42 | **2 350,44** |
| MAE (test) | 150 553 | **136 695** |
| RMSE (test) | 186 080 | **162 813** |
| MAPE (test) | 8,74 % | **8,24 %** |

Le modèle multiplicatif est meilleur sur tous les critères et est retenu.

### 4.3 Sensibilité au traitement du COVID-19

| Modèle | α | β | γ | MAE | RMSE | MAPE |
|---|---|---|---|---|---|---|
| Avec COVID (historique complet) | 1,0000 | 0,0000 | 0,0000 | 136 695 | 162 813 | 8,24 % |
| Sans COVID (sensibilité) | 0,2861 | 0,0000 | 0,7139 | 266 331 | 350 846 | 15,84 % |

Retirer la période COVID-19 change nettement les paramètres et **dégrade** la précision sur 2023-2024. Ce résultat vaut pour cette méthode d'exclusion précise (retrait de 24 mois, qui crée une discontinuité dans la série) ; il ne démontre pas qu'il faille toujours conserver les observations de crise.

![Sensibilité au COVID-19](figures/05_sensibilite_covid.png)

### 4.4 Diagnostics des résidus (modèle final)

| Test | Résultat | Lecture |
|---|---|---|
| Ljung-Box, retard 12 | p = 0,1438 | pas d'autocorrélation significative |
| Ljung-Box, retard 24 | p = 0,1098 | pas d'autocorrélation significative |
| Shapiro-Wilk | W = 0,8343 ; p < 0,0001 | normalité rejetée |

Les résidus sont centrés (moyenne -2 759 ; écart type 135 201). La non-normalité vient de quelques mois extrêmes liés à la pandémie, dont le minimum de -807 377 en avril 2020.

![ACF et PACF des résidus](figures/07_acf_pacf_residus.png)
![Histogramme et Q-Q plot des résidus](figures/08_histogramme_qqplot_residus.png)

### 4.5 Prévisions 2025-2026

Le modèle prolonge la saisonnalité observée avec un niveau supérieur à celui de 2023-2024 : par exemple 1 987 718 arrivées en janvier 2025, 2 283 531 en décembre 2025 et 2 402 842 en décembre 2026. L'intervalle à 95 % a une largeur moyenne d'environ 528 000 arrivées (environ ±264 000).

![Prévisions 2025-2026 avec intervalle à 95 %](figures/06_prevision_2025_2026.png)

<details>
<summary>Tableau complet des prévisions (intervalle à 95 % par approximation normale)</summary>

| Mois | Prévision | Borne basse | Borne haute |
|---|---:|---:|---:|
| 2025-01 | 1 987 718 | 1 723 832 | 2 251 605 |
| 2025-02 | 1 846 957 | 1 583 071 | 2 110 844 |
| 2025-03 | 1 735 171 | 1 471 284 | 1 999 057 |
| 2025-04 | 1 508 878 | 1 244 992 | 1 772 765 |
| 2025-05 | 1 436 101 | 1 172 214 | 1 699 987 |
| 2025-06 | 1 697 397 | 1 433 511 | 1 961 284 |
| 2025-07 | 1 903 558 | 1 639 672 | 2 167 445 |
| 2025-08 | 1 600 236 | 1 336 349 | 1 864 122 |
| 2025-09 | 1 431 823 | 1 167 937 | 1 695 710 |
| 2025-10 | 1 772 640 | 1 508 753 | 2 036 526 |
| 2025-11 | 1 982 706 | 1 718 819 | 2 246 592 |
| 2025-12 | 2 283 531 | 2 019 644 | 2 547 417 |
| 2026-01 | 2 096 798 | 1 832 912 | 2 360 685 |
| 2026-02 | 1 947 851 | 1 683 965 | 2 211 738 |
| 2026-03 | 1 829 529 | 1 565 642 | 2 093 416 |
| 2026-04 | 1 590 560 | 1 326 674 | 1 854 447 |
| 2026-05 | 1 513 494 | 1 249 607 | 1 777 381 |
| 2026-06 | 1 788 463 | 1 524 577 | 2 052 350 |
| 2026-07 | 2 005 230 | 1 741 344 | 2 269 117 |
| 2026-08 | 1 685 328 | 1 421 441 | 1 949 215 |
| 2026-09 | 1 507 624 | 1 243 738 | 1 771 511 |
| 2026-10 | 1 866 072 | 1 602 185 | 2 129 958 |
| 2026-11 | 2 086 753 | 1 822 866 | 2 350 639 |
| 2026-12 | 2 402 842 | 2 138 956 | 2 666 729 |

</details>

## 5. Limites et lecture critique

- **Paramètres à la borne (α = 1, β = 0, γ = 0).** Le niveau est entièrement remis à jour à chaque observation, tandis que la tendance et la saisonnalité restent à leurs valeurs initiales estimées. Cette configuration est liée à l'effondrement quasi nul de 2020 et limite l'interprétation séparée des composantes, même si la précision hors échantillon reste bonne.
- **Intervalles de prévision approximatifs.** Les résidus ne sont pas normaux : l'intervalle ±1,96 σ est indicatif, surtout aux horizons lointains. L'intervalle par bootstrap des résidus s'est révélé instable (largeur moyenne d'environ 15,3 millions d'arrivées, contre environ 528 000), car α = 1 rapproche le niveau d'une marche aléatoire et les erreurs multiplicatives se cumulent. Il n'a pas été retenu.
- **Sensibilité COVID-19 limitée à une seule méthode** (retrait de 24 mois). L'interpolation, les variables d'intervention ou l'estimation robuste n'ont pas été testées.
- **Modèle univarié.** Aucune variable explicative (économie, taux de change, connectivité aérienne, politiques, chocs géopolitiques).
- **Pas de comparaison avec SARIMA ou d'autres familles de modèles** sur cette même série.
- **Données consolidées de cinq publications.** Un risque de différences de définition ou de méthode entre éditions subsiste, malgré le recoupement.
- **Horizon de 24 mois non validé** au-delà des 24 mois de test : les prévisions 2025-2026 sont conditionnelles aux régularités passées.

### Pistes d'amélioration

- Tendance amortie (*damped trend*) et paramètres contraints pour éviter la solution à la borne.
- Optimisation des valeurs initiales du modèle.
- Traitement explicite du COVID-19 (variable d'intervention, interpolation) avec la même validation hors échantillon.
- Comparaison avec ETS/SARIMA et évaluation à origine glissante.
- Évaluation a posteriori des prévisions 2025-2026 avec les chiffres officiels, une fois publiés.

## 6. Structure du dépôt

```
01-Forecasting-Tourist-Arrivals-India/
├── README.md
├── requirements.txt
├── notebooks/
│   └── Holt_Winters_Tourist_Arrivals_India.ipynb   # analyse complète
├── data/
│   └── ITA_India_2015_2024_Consolidated.xlsx       # série mensuelle consolidée
├── outputs/
│   ├── ITA_Forecast_2025_2026.xlsx                 # prévisions et intervalle normal
│   └── ITA_Forecast_2025_2026_Bootstrap.xlsx       # intervalle bootstrap (non retenu)
├── figures/                                        # graphiques utilisés dans ce README
└── report/                                         # rapport complet (optionnel)
```

## 7. Reproduire l'analyse

**Sur Google Colab** : cliquer sur le badge « Open In Colab » en haut de cette page. Le notebook demande le fichier de données à la première cellule (`files.upload()`) : charger `data/ITA_India_2015_2024_Consolidated.xlsx`.

**En local** :

```bash
pip install -r requirements.txt
```

Dans la première cellule du notebook, remplacer l'import `google.colab` par :

```python
import pandas as pd
df = pd.read_excel("../data/ITA_India_2015_2024_Consolidated.xlsx")
```

Le notebook fixe `np.random.seed(42)` pour la simulation bootstrap.

## 8. Équipe et encadrement

Projet réalisé en équipe de deux, dans le cadre du *Curriculum Project on Minor Research Project*, S.Y. M.Sc. (Statistics-Data Science), Department of Mathematics and Statistics, Faculty of Science & Technology, Vishwakarma University, Pune (année 2026-27).

- **Gountante Douti** : codage et construction des modèles
- **Sakshi Khaire** : co-autrice
- **Encadrement** : Dr. Richa Panchgaur

## 9. Références

- Ministry of Tourism, Government of India. *India Tourism Data Compendium 2024*. Market Research Division, New Delhi, 2024.
- Mishra, P. K., Rout, H. B., Pradhan, B. B. « Seasonality in tourism and forecasting foreign tourist arrivals in India ». *Iranian Journal of Management Studies*, 11(4), 2018, pp. 629-658.
- Holt, C. C. (1957) ; Winters, P. R. (1960) : lissage exponentiel avec tendance et saisonnalité.
- Hyndman, R. J., Athanasopoulos, G. *Forecasting: Principles and Practice*. OTexts.
- Lewis, C. D. (1982). *Industrial and Business Forecasting Methods*. Échelle d'interprétation du MAPE.

## 10. Auteur

**Gountante Douti** : Master 2 Statistique et Science des Données, Vishwakarma University (Pune).
GitHub : [jeremydouti2-hub](https://github.com/jeremydouti2-hub) · LinkedIn : [gountante-douti](https://www.linkedin.com/in/gountante-douti)
