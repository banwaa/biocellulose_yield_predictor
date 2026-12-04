# Biocellulose Yield Prediction: Design-Expert vs Machine Learning

A comparative evaluation of Response Surface Methodology (RSM) and machine learning models for predicting bacterial cellulose yield from experimental data generated using Moringa leaf hydrolysate as an alternative carbon source.

## Project Overview

This project investigates the application of machine learning to biocellulose yield prediction and compares its performance with conventional statistical models developed using Design-Expert software.

Experimental data from a response surface experimental design were used to reconstruct Design-Expert's linear and reduced quadratic models in Python. Six machine learning algorithms were subsequently evaluated to determine whether they could improve predictive performance and identify the experimental factors that contribute most to biocellulose production.

The study also examines the limitations of machine learning when working with relatively small experimental datasets and highlights the importance of experimental variability in biological process modelling.

## Project Objectives

- Reconstruct Design-Expert linear and reduced quadratic regression models using Python.
- Develop and evaluate six machine learning regression models.
- Compare predictive performance using repeated 5-fold cross-validation.
- Identify influential experimental factors using permutation importance.
- Compare machine learning feature rankings with Design-Expert's ANOVA results.
- Investigate the effects of experimental variability and dataset size on predictive performance.

## Dataset Description

The dataset contains 87 experimentally completed runs from an original 152-run experimental design generated using Design-Expert.

Each experimental run was conducted in triplicate, with the average biocellulose yield recorded as the response variable.

**Target variable:** Biocellulose yield (g/L)

| Statistical description | Value |
|---|---:|
| Number of experimental runs | 87 |
| Missing values | 0 |
| Mean yield | 7.60 g/L |
| Standard deviation | 3.51 g/L |
| Minimum yield | 1.33 g/L |
| Maximum yield | 15.00 g/L |

### Experimental Factors

Seven independent variables were investigated:

| Code | Factor | Unit | Low | High |
|---|---|---|---:|---:|
| A | Agro (Moringa leaf hydrolysate) | g/L | 50 | 100 |
| B | Peptone | g/L | 5 | 9 |
| C | Yeast extract | g/L | 5 | 9 |
| D | Na2HPO4 | g/L | 2 | 4 |
| E | pH | - | 6.5 | 7.5 |
| F | Incubation time | Days | 3 | 8 |
| G | Citric acid | g/L | 1 | 2 |

The experimental design included center-point and axial runs, meaning some experimental observations extend beyond the nominal low and high factor settings.

One experimental region, corresponding to Agro concentration of 100 g/L and an incubation time of 8 days, was not tested. This contributed to confounding between Agro concentration and incubation time (VIF approximately 8–9).

## Methodology

### 1. Design-Expert Model Reconstruction

The original Design-Expert models were reconstructed in Python using coded experimental factors ranging from -1 to +1.

Two models were considered:

**Linear Regression**
- Incorporates all seven experimental factors.

**Reduced Quadratic Regression**
- Incorporates the terms retained by Design-Expert's backward elimination procedure:
  - A (Agro)
  - D (Na2HPO4)
  - F (Incubation time)
  - G (Citric acid)
  - A × F
  - D × G
  - D²

The reconstructed models matched Design-Expert's reported R², adjusted R² and predicted R² values.

| Model | R² | Adjusted R² | Predicted R² |
|---|---:|---:|---:|
| Linear | 0.408 | 0.356 | 0.291 |
| Reduced Quadratic | 0.454 | 0.406 | 0.349 |

These values represent the fitted-model statistics and are distinct from the cross-validation results reported below.

### 2. Machine Learning Models

Six machine learning regression algorithms were implemented:

1. Polynomial Ridge Regression
2. Gaussian Process Regression
3. Random Forest Regression
4. XGBoost Regression
5. Support Vector Regression (SVR)
6. LightGBM Regression

Each algorithm was evaluated using two feature configurations:

- **Seven-factor configuration:** All seven original experimental variables.
- **Reduced-term configuration:** The seven terms retained by Design-Expert's reduced quadratic model.

### 3. Model Evaluation

A repeated 5-fold cross-validation approach was implemented using 10 different random seeds.

The evaluation metrics were:

- **R² (Coefficient of Determination):** Measures the proportion of variance explained by the model.
- **RMSE (Root Mean Squared Error):** Measures prediction error in g/L.

Both Design-Expert models were evaluated using the same cross-validation approach to provide a consistent comparison.

### 4. Feature Importance Analysis

Permutation importance was used to investigate the contribution of individual experimental factors.

The analysis was performed using held-out observations across repeated 5-fold cross-validation splits, with 10 permutation repeats per held-out fold.

The resulting importance rankings were compared against Design-Expert's ANOVA F-values using Spearman rank correlation.

## Results and Model Comparison

The table below presents the average cross-validation performance of the evaluated models.

| Model | Seven Factors R² | RMSE (g/L) | Reduced Terms R² | RMSE (g/L) |
|---|---:|---:|---:|---:|
| Design-Expert Linear | 0.286 | 2.952 | - | - |
| Design-Expert Reduced Quadratic | - | - | 0.320 | 2.879 |
| Polynomial Ridge | 0.051 | 3.403 | 0.272 | 2.980 |
| Gaussian Process | 0.285 | 2.954 | 0.285 | 2.953 |
| Random Forest | 0.204 | 3.117 | 0.307 | 2.908 |
| XGBoost | 0.206 | 3.113 | 0.321 | 2.879 |
| SVR | -0.064 | 3.602 | 0.273 | 2.977 |
| LightGBM | 0.187 | 3.149 | 0.321 | 2.880 |

### Key Findings

**1. Identification of influential experimental factors**

Agro concentration, incubation time and Na2HPO4 emerged as the dominant factors influencing model predictions.

Peptone, yeast extract, pH and citric acid showed negligible permutation importance across most evaluated models.

The machine learning models demonstrated strong agreement with Design-Expert's ANOVA factor rankings, with Spearman correlations ranging from 0.85 to 0.91.

**2. Predictive performance**

No machine learning model demonstrated a meaningful predictive improvement over Design-Expert's reduced quadratic model.

XGBoost and LightGBM achieved the closest performance, with cross-validation R² values of approximately 0.321 and RMSE values of approximately 2.88 g/L.

**3. Model complexity and feature selection**

Models supplied with all seven experimental factors generally performed less effectively than those supplied with the reduced Design-Expert terms.

This suggests that including weakly informative variables and introducing additional model complexity can limit generalisation when working with relatively small experimental datasets.

**4. Experimental variability**

The standard deviation between identical center-point runs was approximately 3.4 g/L, estimated from 10 observations.

This variability was substantial relative to the overall variation in the dataset, suggesting that experimental noise represents an important limitation to predictive accuracy.

## Limitations

- Only 87 of the 152 originally designed experimental runs were completed.
- The untested Agro 100 g/L and 8-day incubation combination limited the separation of Agro and incubation effects.
- Reduced quadratic terms were selected using all 87 observations, potentially introducing feature-selection bias into subsequent model evaluations.
- The relatively small number of center-point replicates limits the reliability of the experimental noise estimate.
- Predictive performance was constrained by experimental variability and the limited sample size.

## Recommendations for Further Research

- Standardise inoculum preparation, age, size and optical density.
- Maintain consistency in Moringa leaf hydrolysate preparation and experimental batches.
- Standardise vessel geometry, culture volume and drying protocols.
- Increase center-point replicates to obtain a more reliable estimate of experimental variability.
- Complete the untested Agro 100 g/L and 8-day incubation combination.
- Conduct additional confirmation experiments at predicted optimum conditions.

## Technologies and Tools

**Programming:** Python

**Data Analysis:** Pandas, NumPy, SciPy

**Visualisation:** Matplotlib, Seaborn

**Machine Learning:** Scikit-learn, XGBoost, LightGBM

**Environment:** Jupyter Notebook

**Statistical Modelling:** Design-Expert, Linear Regression, Response Surface Methodology

## Repository Structure

```text
biocellulose-yield-prediction/
│
├── README.md
├── requirements.txt
├── biocellulose_yield_predictor.ipynb
├── biocellulose_yield.csv
│
└── outputs/
    ├── yield_histogram.png
    ├── model_scores.csv
    ├── all_models.png
    ├── feature_importance.png
    ├── Polynomial ridge.png
    ├── Gaussian Process.png
    ├── Random Forest.png
    ├── XGBoost.png
    ├── SVR.png
    └── LightGBM.png
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/banwaa/biocellulose-yield-prediction.git
```

Navigate to the project directory:

```bash
cd biocellulose-yield-prediction
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook biocellulose_yield_predictor.ipynb
```

The notebook reads the dataset from the project root directory and saves generated tables and visualisations in the `outputs/` directory.

## Conclusion

This project demonstrates how machine learning can be integrated into experimental microbiology and bioprocess modelling.

Although the evaluated machine learning models did not meaningfully outperform the established Design-Expert reduced quadratic model, they independently identified the major experimental factors influencing biocellulose yield.

The findings highlight an important consideration in biological machine learning: improving experimental consistency, increasing the number of observations and addressing untested experimental conditions may be more beneficial than simply introducing more complex algorithms.

---

**Author:** Abdulrahman Alao

**Research Area:** Microbiology | Machine Learning | Bioprocess Modelling

**Project Focus:** Applying machine learning to experimental biological data and bioprocess optimisation.
