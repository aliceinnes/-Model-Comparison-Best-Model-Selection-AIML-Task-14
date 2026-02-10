# 🏆 Task 14: Model Comparison (AutoML)

## 📌 Project Overview
In this final task, we acted as "Model Selectors." Instead of guessing which algorithm is best, we trained **four different models** on the Titanic dataset and compared their performance side-by-side using the same Test Set.

## 🥊 The Contenders
1.  **Logistic Regression:** The baseline linear model.
2.  **Decision Tree:** A rule-based model (max depth limited to 5).
3.  **Random Forest:** An ensemble of 100 trees.
4.  **SVM:** A powerful classifier using hyperplanes.

## 📊 The Results (Leaderboard)
The models were ranked by **Accuracy**:

| Rank | Model | Accuracy | Observation |
| :--- | :--- | :--- | :--- |
| **1** | **Random Forest** | **~83%** | The ensemble method captured complex patterns best. |
| **2** | **Decision Tree** | ~80% | Good, but slightly prone to overfitting. |
| **3** | **SVM** | ~79% | Solid performance, similar to Logistic Regression. |
| **4** | **Logistic Reg** | ~78% | The simplest model performed worst, proving the data has non-linear patterns. |

## 🏁 Conclusion
We selected **Random Forest** as the best model because it had the highest Accuracy and F1-Score. It has been saved for deployment.

## 📂 Deliverables
* `task14_comparison.ipynb`: The automation script.
* `best_titanic_model.pkl`: The saved file of the winning model.