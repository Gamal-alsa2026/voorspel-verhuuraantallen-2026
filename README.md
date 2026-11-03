# Voorspel verhuuraantallen 2026

Portfolio-opdracht 2 voor Machine Learning (Applied Data Science & AI, De Haagse Hogeschool).
We voorspellen het aantal verhuurde fietsen per uur voor de fietsverhuurder CityBike, in de Kaggle-competitie
[Voorspel verhuuraantallen 2026](https://www.kaggle.com/competitions/voorspel-verhuuraantallen-2026).

## Team (Groep 3)

| Naam | Studentnummer | Kaggle-gebruikersnaam |
|---|---|---|
| Melih Bagci | 24099112 | Melih Bagci |
| Gamal Al Sabaeei | 25023497 | Gamal AL-sabaei |
| Rayan el Mourabit | 25025678 | Rayanell |

## De opdracht

- **Data:** verhuurdata per uur van 1-1-2011 t/m 30-11-2012, met kalender- en weersgegevens.
- **Doel:** het aantal verhuurde fietsen (`cnt`) per uur voorspellen voor 1 t/m 19 december 2012.
- **Metric:** RMSE op Kaggle; de minimumeis is 80.

## Aanpak

Het notebook volgt de stappen van het data-scienceproces:

| Hoofdstuk | Inhoud |
|---|---|
| H4 | Exploratieve data-analyse en opschonen |
| H5 | Time series feature engineering: trend, Fourier-analyse, seizoensdecompositie, autocorrelatie, feestdagen, daglicht |
| H6 | Modelleren: lineaire regressie (OLS, Ridge, Lasso), KNN, Decision Tree, Random Forest, XGBoost, SARIMAX, Prophet, een hybride model en stacking |
| H7 | Bevindingen en Kaggle-scores |
| H8 | Conclusie en advies aan CityBike |

Alle modellen zijn beoordeeld met tijdreeks-cross-validatie (`TimeSeriesSplit`, 5 folds van 456 uur).

## Resultaten

| Model | CV-RMSE | Kaggle public score |
|---|---|---|
| Stacking (XGBoost + hybride) | 52,4 | *invullen* |
| Hybride (lineair + XGBoost) | 54,8 | *invullen* |
| XGBoost | 59,0 | *invullen* |
| Ridge | 66,7 | *invullen* |

Het volledige overzicht van alle 11 modellen staat in hoofdstuk 7 van het notebook.

## Structuur

```
├── voorspel_verhuuraantallen.ipynb   # het notebook
├── train.csv                         # trainingsdata (Kaggle)
├── test.csv                          # testdata (Kaggle)
├── sample_submission.csv             # voorbeeld van het inleverbestand
├── submissions/                      # Kaggle-inzendingen, één per model
├── requirements.txt
└── README.md
```

## Uitvoeren

```bash
pip install -r requirements.txt
jupyter notebook voorspel_verhuuraantallen.ipynb
```

De csv-bestanden moeten in dezelfde map staan als het notebook. Het hele notebook draait in ongeveer een half uur.

## Bronnen en GenAI

De data komt uit de Kaggle-competitie. Het gebruik van generatieve AI en alle bronnen staan in hoofdstuk 9 van het notebook.
