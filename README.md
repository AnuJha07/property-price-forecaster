🔍 Overview
This project uses a Random Forest Regressor to predict median house prices in California. The model was trained and evaluated on the California Housing Dataset, which contains data from the 1990 California census.
Key highlights:

End-to-end ML pipeline: data preprocessing → feature engineering → model training → evaluation
Random Forest algorithm for robust, high-accuracy predictions
Handles non-linear relationships between features effectively
Resistant to overfitting compared to single decision trees

📊 Dataset
California Housing Dataset (from sklearn.datasets)
Property      Details
Samples        20640
Features       8input features
Target         Median house value(in $100,000s)
Source         1990 California Census

Features used:

Feature      Description
MedInc          Median income in block groupHouse
AgeMedian       house age in block group
AveRooms        Average number of rooms per household
AveBedrms       Average number of bedrooms per household
Population      Block group population
AveOccup        Average number of household members
Latitude        Block group latitude
Longitude       Block group longitude  

Why Random Forest?

*Handles non-linear relationships effectively
*Robust to outliers and noise
*Built-in feature importance ranking
*Low risk of overfitting via bagging technique