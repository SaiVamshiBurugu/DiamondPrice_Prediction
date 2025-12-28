# Diamond Price Prediction

This project focuses on predicting the price of diamonds based on various attributes such as carat, cut, color, clarity, and dimensions.

## 📌 GitHub Repository
[https://github.com/SaiVamshiBurugu/DiamondPrice_Prediction](https://github.com/SaiVamshiBurugu/DiamondPrice_Prediction)

## 📊 Dataset
The dataset used in this project is the **Diamonds** dataset, available via the `seaborn` library. It contains **53,940** observations with **10 features**.

### Features:
- **carat**: Weight of the diamond.
- **cut**: Quality of the cut (Fair, Good, Very Good, Premium, Ideal).
- **color**: Diamond color, from J (worst) to D (best).
- **clarity**: A measurement of how clear the diamond is (I1 (worst), SI2, SI1, VS2, VS1, VVS2, VVS1, IF (best)).
- **depth**: Total depth percentage = z / mean(x, y) = 2 * z / (x + y).
- **table**: Width of top of diamond relative to widest point.
- **x**: Length in mm.
- **y**: Width in mm.
- **z**: Depth in mm.
- **price**: Price in US dollars (Target variable).

## 🛠 Workflow
1.  **Data Extraction**: Loading the dataset using `seaborn`.
2.  **Data Cleaning**: 
    - Dropped rows with invalid dimensions (`x`, `y`, or `z` == 0).
3.  **Preprocessing**:
    - **Label Encoding**: Converted categorical features (`cut`, `color`, `clarity`) into numerical values.
    - **Scaling**: Used `StandardScaler` to normalize the feature set.
4.  **Model Building**:
    - Linear Regression
    - K-Nearest Neighbors (KNN)
    - Decision Tree Regressor
    - Random Forest Regressor
    - Gradient Boosting Regressor
5.  **Evaluation**: Models were evaluated using **RMSE** (Root Mean Squared Error) and **R² Score**.

## 📈 Model Performance
All models were tested on a 25% test set.

| Model | Test RMSE | Test R² Score |
| :--- | :--- | :--- |
| **Linear Regression** | ~1199.62 | 0.878 |
| **KNN** | ~752.71 | 0.952 |
| **Decision Tree** | ~600.31 | 0.970 |
| **Random Forest** | **~460.32** | **0.982** |
| **Gradient Boosting** | ~566.15 | 0.973 |

✨ **Result:** The **Random Forest Regressor** provided the best performance with an R² score of nearly **0.98**.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/SaiVamshiBurugu/DiamondPrice_Prediction
   ```
2. Open the notebook `Diamond_Price_Prediction.ipynb` in Jupyter Notebook or Google Colab.
3. Run the cells to reproduce the analysis.

## 📦 Libraries Used
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`
