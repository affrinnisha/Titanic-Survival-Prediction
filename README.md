# Titanic Survival Prediction

A machine learning internship project that explores the Titanic passenger dataset to understand which characteristics were associated with survival.

- **Problem type:** Supervised learning, binary classification
- **Target variable:** `survived` (0 = did not survive, 1 = survived)
- **Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Week 1: Explore a Dataset

| Item | Link |
| ---- | ---- |
| Colab notebook | [Titanic_Survival_Prediction_Week1](https://colab.research.google.com/drive/19zT3t8h7ImGGyGWQ3Zua2uAkHBbonalr?usp=sharing) |
| Report (PDF) | [Titanic_Week1_Report.pdf](Titanic_Week1_Report.pdf) |
| Article read | [IBM: Supervised vs. Unsupervised Learning](https://www.ibm.com/think/topics/supervised-vs-unsupervised-learning) |

### What was done
- Explained supervised vs unsupervised learning with two real examples of each
- Loaded the dataset with pandas: 891 rows, 15 columns; checked data types, missing values and basic statistics
- Created 4 visualisations: age histogram, survival count, survival by gender and a correlation heatmap

### Key findings
- About 38% of passengers survived
- Gender and passenger class showed the strongest relationship with survival
- `age`, `deck`, `embarked` and `embark_town` have missing values to handle in Week 2

## Repository contents
```
Titanic-Survival-Prediction/
├── Titanic_Survival_Prediction_Week1.ipynb
├── Titanic_Week1_Report.pdf
└── README.md
```

## Dataset
[Titanic dataset (seaborn-data)](https://github.com/mwaskom/seaborn-data), loaded directly with `pd.read_csv()`.
