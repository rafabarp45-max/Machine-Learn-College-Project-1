📌 Project Overview
The primary goal is to automate the process of determining an abalone's age, which is traditionally a manual, time-consuming, and invasive task (requiring shell cutting and microscopic observation). Through regression models, we aim to provide a non-invasive method to estimate age using features such as weight, length, and diameter.

🛠️ Methodology (CRISP-DM)
The project follows the CRISP-DM framework stages:

Business Understanding: Defining the business problem within the aquaculture industry.

Data Understanding: Exploratory Data Analysis (EDA) and correlation visualization (heatmaps, scatter plots).

Data Preparation: Handling outliers, encoding categorical variables (Sex), and data normalization.

Modeling: Implementation of Linear Regression, Ridge, and Lasso models.

Evaluation: Model comparison using metrics such as MAE, MSE, RMSE, and R².

📂 Repository Structure
abalone.csv: The original dataset.

CA1 Rafael Da Rosa Barp.ipynb: Jupyter Notebook containing all Python code, EDA, and model development.

CA1 Report - Rafael Da Rosa Barp.pdf: Comprehensive technical report detailing decisions, methodology, and conclusions.

🚀 Technologies Used
Python 3.x

Pandas & NumPy: Data manipulation and processing.

Scikit-Learn: Machine Learning modeling and preprocessing.

Matplotlib & Seaborn: Data visualization.

📊 Key Insights
The relationship between physical measurements and weight follows an allometric (non-linear) growth pattern.

Regularization models (Ridge and Lasso) were implemented to address multicollinearity.

The Shell_weight variable proved to be one of the strongest predictors for the number of rings.

📋 How to Run
Clone this repository: git clone https://github.com/your-username/abalone-ml-project.git

Install the required libraries: pip install pandas numpy matplotlib seaborn scikit-learn

Open CA1 Rafael Da Rosa Barp.ipynb in Jupyter Notebook or Google Colab.

✍️ Author
Rafael Da Rosa Barp Data Analytics Student at CCT College Dublin.
