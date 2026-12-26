# 🦠 COVID-19 Mortality Prediction

**Comparing six machine learning models that predict patient outcomes from early COVID-19 case records**, and showing why accuracy alone can mislead.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

[Key lesson](#-key-lesson) · [Results](#-results) · [How it works](#-how-it-works) · [Main notebook](covid.ipynb) · [Second notebook](covid2.ipynb)

> This is an educational project based on early 2020 data. It is not a clinical tool.

## 💡 Key lesson

Only 63 of the 1,085 patients in the full dataset died, so a model can look accurate while missing most deaths:

| K-Nearest Neighbors, trained on | Accuracy | Recall (deaths found) |
|---|---|---|
| Full, imbalanced data | **96%** | **33%** |
| Smaller, more balanced data | 95% | 81% |

The first model looks slightly better on accuracy but misses two out of three deaths. That is why this project also reports recall, precision and F1.

## 📊 Results

On the smaller, more balanced dataset:

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| **K-Nearest Neighbors (tuned)** | **0.95** | **1.00** | **0.81** | **0.90** |
| Decision Tree | 0.84 | 0.67 | 0.62 | 0.64 |
| Support Vector Machine | 0.88 | 0.86 | 0.50 | 0.63 |
| Logistic Regression | 0.88 | 0.71 | 0.50 | 0.59 |
| Gaussian Naive Bayes | 0.57 | 0.37 | 1.00 | 0.54 |
| Random Forest | 0.84 | 1.00 | 0.31 | 0.47 |

<details>
<summary>How far can these numbers be trusted?</summary>

The test sets are small (56 patients or fewer), and each model used a different random split. Treat the ranking as a guide, not proof. A fairer comparison would use the same cross-validation folds for every model.
</details>

## 🔧 How it works

```mermaid
flowchart LR
    A[Patient records] --> B[Clean data and<br/>fill missing values]
    B --> C[Encode location,<br/>gender and symptoms]
    C --> D[Days from symptoms<br/>to hospital]
    D --> E[Train 6 models]
    E --> F[Compare with<br/>4 metrics]
```

The notebooks also explore outcomes by age, gender and travel history.

## 🚀 Explore it

```bash
git clone https://github.com/auishikpyne/COVID-19-Mortality-Prediction.git
cd COVID-19-Mortality-Prediction
pip install jupyter pandas scikit-learn seaborn matplotlib scipy openpyxl
jupyter notebook covid.ipynb
```

The notebooks were written with 2020 library versions, so some cells may need small updates. All results are saved in them and can be read on GitHub.

## 👤 Author

**Auishik Pyne** · AI/ML Engineer

[Portfolio](https://auishikpyne.github.io) · [LinkedIn](https://www.linkedin.com/in/auishikpyne/) · [More projects](https://github.com/auishikpyne?tab=repositories)
