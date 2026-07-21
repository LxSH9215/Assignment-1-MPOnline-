# Medical Insurance Cost Prediction

## Objective
The objective of this project is to develop a Multiple Linear Regression model to estimate the medical insurance charges of customers based on their personal and health-related information.

## Dataset Link
[Medical Cost Personal Insurance Dataset on Kaggle](https://www.kaggle.com/datasets/mirichoi0218/insurance)

## Libraries Used
* Pandas (Data manipulation and preprocessing)
* Scikit-Learn (Model building, splitting, and evaluation)
* Matplotlib (Data visualization)

## Methodology
1. **Data Understanding**: Loaded the dataset and identified numerical, categorical, and target variables.
2. **Data Preprocessing**: Checked for missing values, applied one-hot encoding to categorical features (`sex`, `smoker`, `region`), and split the data into 80% training and 20% testing sets.
3. **Model Development**: Trained a Multiple Linear Regression model on the training data.
4. **Model Evaluation**: Tested the model's performance using MAE, MSE, and R-squared metrics, and visualized the results using a scatter plot.

## Results
* **Mean Absolute Error (MAE)**: [Insert your MAE result]
* **Mean Squared Error (MSE)**: [Insert your MSE result]
* **R-squared Score**: [Insert your R2 result]

## Conclusion
The model highlights that smoking status, age, and BMI are primary drivers of medical insurance charges. While the linear regression model explains a significant amount of the variance, its main limitation is the inability to perfectly capture complex, non-linear health relationships, which can sometimes result in underpredicting costs for complex, high-risk medical scenarios.
