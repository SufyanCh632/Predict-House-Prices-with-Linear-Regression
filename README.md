# Predict-House-Prices-with-Linear-Regression
California Housing Price Prediction using Linear Regression
📌 Project Overview

This project uses the California Housing Dataset from sklearn.datasets to build a Linear Regression model that predicts house prices based on various features such as income, house age, population, and location.

The model is trained and evaluated using:

Mean Squared Error (MSE)

R² Score

📊 Dataset Information

The dataset used is:

California Housing Dataset

It contains housing data from California districts with the following features:

Feature	Description
MedInc	Median income in block group
HouseAge	Median house age
AveRooms	Average number of rooms
AveBedrms	Average number of bedrooms
Population	Block population
AveOccup	Average house occupancy
Latitude	Latitude coordinate
Longitude	Longitude coordinate
MedHouseVal	Median house value (Target Variable)
🧠 Machine Learning Model

The model used in this project is:

Linear Regression

Linear Regression predicts house prices by fitting a linear equation to observed data.

⚙️ Technologies & Libraries Used

Python

Pandas

NumPy

Scikit-learn

🚀 How the Project Works

Load the California Housing dataset.

Convert it into a Pandas DataFrame.

Separate features (X) and target (y).

Split dataset into training (80%) and testing (20%).

Train the Linear Regression model.

Evaluate performance using:

Mean Squared Error (MSE)

R² Score

Predict house price for new custom data.

📈 Model Evaluation Metrics

Mean Squared Error (MSE)
Measures average squared difference between predicted and actual values.

R² Score
Indicates how well the model explains variance in the target variable.
R² ranges from 0 to 1 (higher is better).

Example Prediction

The model predicts house price using custom input:

new_data = pd.DataFrame({
    'MedInc': [5],
    'HouseAge': [30],
    'AveRooms': [6],
    'AveBedrms': [1],
    'Population': [500],
    'AveOccup': [3],
    'Latitude': [34.05],
    'Longitude': [-118.25]
})

Output example:

Predicted House Price: $XXX,XXX.XX
🛠 Installation & Setup
1️⃣ Install Required Libraries
pip install pandas numpy scikit-learn
2️⃣ Run the Script
python house_price.py




