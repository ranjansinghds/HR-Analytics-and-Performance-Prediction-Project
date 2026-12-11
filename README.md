# HR Analytics and Employee Attrition Prediction

## 📌 Project Overview

This project focuses on analyzing employee data to understand workforce trends, employee satisfaction, and the factors associated with employee attrition.

Using the Human Resources dataset, the project explores different aspects of employee behavior, including job satisfaction, salary, work-life balance, job roles, and working experience.

The project also applies Machine Learning and Deep Learning techniques to predict employee attrition and understand the factors that may influence an employee's decision to leave an organization.

## 🎯 Business Problem and Objectives

### Business Problem

Employee attrition is a significant challenge for organizations because losing experienced employees can increase recruitment and training costs, disrupt team productivity, and affect overall workforce stability.

HR departments need to understand why employees leave, identify workforce groups with higher attrition rates, and develop effective employee retention strategies.

However, making these decisions without analyzing employee data can make it difficult to identify attrition patterns and prioritize areas that require attention.

This project uses HR analytics and machine learning to investigate employee attrition patterns and explore how predictive modeling can support HR decision-making.

### Why Employee Attrition Matters?

Employee attrition can affect organizations in several ways:

- Increased recruitment and employee replacement costs.
- Additional time and resources required for training new employees.
- Loss of organizational knowledge and experienced employees.
- Potential disruption to team performance and productivity.
- Challenges in workforce planning and employee retention.

### Project Objectives

The main objectives of this project are to:

1. Analyze employee demographics, job roles, compensation, satisfaction, and other workforce characteristics.
2. Calculate overall employee attrition rates and compare attrition across different departments and employee groups.
3. Investigate employee characteristics associated with attrition using exploratory and statistical analysis.
4. Identify workforce segments that may require additional attention from HR teams.
5. Develop and evaluate machine learning classification models to predict employee attrition.
6. Interpret model predictions and identify important features associated with attrition.
7. Provide data-driven recommendations to support employee retention strategies and workforce planning.

### Business Value

The findings from this project can help HR teams:

- Understand employee attrition patterns and workforce trends.
- Identify departments and employee groups with relatively higher attrition rates.
- Investigate workplace factors associated with employee departures.
- Prioritize employee engagement and retention initiatives.
- Use predictive model outputs as decision-support information for further HR investigation.
- Support more informed workforce planning and HR strategies.

The predictive model is intended to support HR decision-making rather than replace human judgment or make automated employment decisions.

## 📂 Project Structure

```
HR-Analytics-and-Performance-Prediction-Project/
│
├── Human_Resources_Png/                       # Images of Problem statement
│
├── Human_Resources_Project_Png/               # Visualizations generated during analysis
│
├── Human_Resources.csv                        # Dataset containing employee information
│
├── human_resources_department_project.ipynb   # Jupyter Notebook with analysis and findings
│
└── README.md                                  # Project documentation
```

## 📊 Dataset

The dataset, `Human_Resources.csv`, includes employee information with features such as:

- **Employee ID**: Unique identifier for each employee.
- **Age**: Employee's age.
- **Department**: Department in which the employee works.
- **Education**: Level of education attained.
- **Job Role**: Specific role or position of the employee.
- **Marital Status**: Marital status of the employee.
- **Years at Company**: Tenure of the employee within the company.
- **Job Satisfaction**: Self-reported job satisfaction level.
- **Performance Rating**: Performance evaluation score.

## 🚀 Installation

### 1️⃣ Clone the repository:

```bash
git clone https://github.com/ranjansinghds/Human-Resource-Department-Project.git
cd Human-Resource-Department-Project
```

### 2️⃣ Install dependencies:

Ensure you have the following Python packages installed:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`

You can install them using pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## 🔍 Methodology

### 1. **Data Preprocessing**

- **Handling Missing Values**: Identified and addressed any missing data in the dataset.
- **Encoding Categorical Variables**: Converted categorical features such as `Department`, `Education`, and `Job Role` into numerical representations.
- **Feature Scaling**: Standardized numerical features to ensure uniformity.

### 2. **Exploratory Data Analysis (EDA)**

- **Visualized distributions** of key features to understand data patterns.
- **Correlation Analysis**: Examined relationships between different features to identify potential predictors of employee satisfaction and performance.
- **Trend Analysis**: Investigated trends across departments, job roles, and other categorical variables.

### 3. **Model Building**

- **Predictive Modeling**: Developed machine learning models to predict employee performance ratings based on available features.
- **Model Evaluation**: Assessed model performance using metrics like accuracy, precision, recall, and F1-score.

## 📊 Visualizations

Here are some visualizations from the project:

  ![alt text](https://github.com/ranjansinghds/Human-Resource-Department-Project/blob/main/Human_Resources_Project_Png/Histogram.png)
  ![alt text](https://github.com/ranjansinghds/Human-Resource-Department-Project/blob/main/Human_Resources_Project_Png/boxplot%20of%20JobRole%20vs.%20Monthly%20Income.png)
  ![alt text](https://github.com/ranjansinghds/Human-Resource-Department-Project/blob/main/Human_Resources_Project_Png/boxplot.png)
  ![alt text](https://github.com/ranjansinghds/Human-Resource-Department-Project/blob/main/Human_Resources_Project_Png/Countplot_Age_Attrition.png)
  ![alt text](https://github.com/ranjansinghds/Human-Resource-Department-Project/blob/main/Human_Resources_Project_Png/Heatmap.png)
  ![alt text](https://github.com/ranjansinghds/Human-Resource-Department-Project/blob/main/Human_Resources_Project_Png/Kdeplot.png)
  ![alt text](https://github.com/ranjansinghds/Human-Resource-Department-Project/blob/main/Human_Resources_Project_Png/Subplot%20countplot_MaritalStatus_JobRole_JobInvolvement_JobLevel_Attrition.png)

## 🛠️ Technologies Used

- **Python**
- **Pandas & NumPy**
- **Matplotlib & Seaborn**
- **Scikit-learn**
- **Jupyter Notebook**
- **Keras**
- **TensorFlow**
- **Jupiter Notebook**

## 💡 Key Learnings

- Through this project, I gained practical experience in:
- Working with real-world HR datasets.
- Data cleaning and preprocessing.
- Exploratory Data Analysis and data visualization.
- Understanding employee attrition patterns.
- Feature encoding and scaling.
- Building classification models using Scikit-learn.
- Developing neural networks using TensorFlow and Keras.
- Evaluating and comparing Machine Learning and Deep Learning models.
- Interpreting classification reports and confusion matrices.

## 📌 Future Improvements

- **Advanced Predictive Models**: Implement more complex models to improve prediction accuracy.
- **Employee Retention Analysis**: Extend the analysis to understand factors influencing employee retention.
- **Interactive Dashboards**: Develop dashboards to allow dynamic exploration of HR metrics.

**⭐ If you find this project useful, feel free to explore the repository and share your feedback.**