# Medical Insurance Cost Prediction Using Machine Learning

## Project Overview
This project predicts medical insurance costs using Machine Learning algorithms. It analyzes customer details such as age, sex, BMI, number of children, smoking habits, and region to estimate insurance charges.

Two Machine Learning algorithms, Linear Regression and Random Forest Regression, are used to predict insurance costs and compare their performance.

## Objectives
- To analyze medical insurance data.
- To identify factors affecting insurance charges.
- To visualize insurance data using graphs.
- To build Machine Learning prediction models.
- To compare Linear Regression and Random Forest algorithms.
- To predict insurance costs for new customers.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
The project uses the Medical Insurance Dataset (`insurance.csv`).

**Dataset Features:**
- Age – Age of the customer.
- Sex – Gender of the customer.
- BMI – Body Mass Index.
- Children – Number of children.
- Smoker – Smoking status.
- Region – Residential region.
- Charges – Medical insurance cost.

## Project Workflow

1. Download the insurance dataset.
2. Import the required Python libraries.
3. Load and explore the dataset.
4. Check missing values and statistical information.
5. Perform data visualization.
6. Encode categorical variables using Label Encoder.
7. Split the dataset into training and testing data.
8. Train Linear Regression and Random Forest models.
9. Evaluate model performance using R2 Score, MAE, and RMSE.
10. Identify important features.
11. Predict insurance costs for new customers.

## Data Visualization
The following visualizations are used:
- Insurance Charges Distribution – Histogram.
- Age vs Insurance Charges – Scatter Plot.
- BMI vs Insurance Charges – Scatter Plot.
- Smoker vs Charges – Box Plot.
- Correlation Matrix – Heatmap.
- Feature Importance – Bar Plot.

## Machine Learning Algorithms

### 1. Linear Regression
Used to predict insurance charges by identifying relationships between input features and insurance costs.

### 2. Random Forest Regression
Uses multiple decision trees to predict insurance costs and identify important features.

## Model Evaluation
The models are evaluated using:

- **R2 Score:** Measures how well the model predicts the target values.
- **MAE:** Measures the average prediction error.
- **RMSE:** Measures prediction error while giving more weight to larger errors.

## Prediction
The trained Random Forest model predicts the insurance cost for a new customer using their age, sex, BMI, children, smoking status, and region.

## Conclusion
This project demonstrates how Machine Learning can be used to predict medical insurance costs. By comparing Linear Regression and Random Forest Regression, the project helps understand the relationship between customer details and insurance charges.

It also provides data visualization, feature importance analysis, and insurance cost prediction for new customers.

## How to Run the Project
1. Download or clone the project repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run all the cells.
5. View the analysis, visualizations, model evaluation, and predicted insurance cost.

## Author
BCA Student
