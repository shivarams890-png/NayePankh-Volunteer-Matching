# 🤝 NayePankh Volunteer Matching ML Project

## 🔗 GitHub Repository

Repository Link:

https://github.com/shivarams890-png/NayePankh-Volunteer-Matching

---

## 📋 Project Overview

NayePankh Volunteer Matching is a Machine Learning-based classification project that predicts the most suitable organization type for volunteers based on their demographic details, availability, location, and skills.

This project demonstrates the complete Machine Learning workflow including:

* Data Collection
* Data Preprocessing
* Feature Engineering
* Skills Encoding using MultiLabelBinarizer
* Model Building
* Model Evaluation
* Data Visualization

---

## 📊 Dataset Information

### Dataset File

`Volunteer-match.csv`

### Dataset Features

| Feature              | Description                   |
| -------------------- | ----------------------------- |
| Volunteer Name       | Name of volunteer             |
| Age                  | Age of volunteer              |
| Gender               | Gender of volunteer           |
| Skills               | Skills possessed by volunteer |
| Availability         | Full-time / Part-time         |
| Location             | Volunteer location            |
| Type of Organization | Target organization category  |

### Dataset Statistics

* Total Records: 64
* Number of Classes: 3
* Classification Type: Multi-Class Classification

### Organization Categories

* Healthcare
* Youth Development
* Pet and Animal Service

---

## 🔧 Technologies Used

* Python 3
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* Jupyter Notebook

---

## ⚙️ Data Preprocessing

The following preprocessing techniques were applied:

### 1. Data Cleaning

* Dataset loaded using Pandas
* Checked for missing values
* Prepared data for Machine Learning

### 2. Label Encoding

Categorical columns were converted into numerical values using LabelEncoder.

Encoded columns:

* Gender
* Availability
* Location
* Type of Organization

### 3. Skills Encoding

The Skills column contains multiple skills for each volunteer.

MultiLabelBinarizer was used to convert skills into binary numerical features suitable for Machine Learning models.

### 4. Feature Selection

Input Features:

* Age
* Gender
* Availability
* Location
* Encoded Skills

Target Feature:

* Type of Organization

### 5. Train-Test Split

Dataset was divided into:

* 80% Training Data
* 20% Testing Data

Using:

```python
train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

---

## 📈 Data Visualization

The project includes the following visualizations:

### 1. Organization Distribution Graph

Displays the distribution of volunteers among different organization categories.

### 2. Gender Distribution Graph

Displays the percentage distribution of male and female volunteers.

### 3. Model Accuracy Comparison Graph

Compares the performance of Logistic Regression and Random Forest models.

---

## 🤖 Machine Learning Models

### 1. Logistic Regression

Logistic Regression was used as a baseline classification model.

#### Performance

* Accuracy: 61.54%
* F1 Score: 0.556

---

### 2. Random Forest Classifier

Random Forest Classifier was used as an ensemble learning model.

#### Performance

* Accuracy: 76.92%
* F1 Score: 0.691

---

## 📊 Model Comparison

| Model                    | Accuracy | F1 Score |
| ------------------------ | -------- | -------- |
| Logistic Regression      | 61.54%   | 0.556    |
| Random Forest Classifier | 76.92%   | 0.691    |

### Best Performing Model

✅ Random Forest Classifier

Accuracy: **76.92%**

---

## 📉 Evaluation Metrics

The following metrics were used:

* Accuracy Score
* F1 Score
* Confusion Matrix

### Logistic Regression Results

* Accuracy: 61.54%
* F1 Score: 0.556

### Random Forest Results

* Accuracy: 76.92%
* F1 Score: 0.691

---

## 📁 Project Structure

```text
NayePankh_ML_Project/
│
├── README.md
├── Volunteer-match.csv
├── volunteer.ipynb
│
├── charts/
│   ├── Accuracy_comparasion_Graph.jpg
│   ├── Distribution_graph.jpg
│   └── Gender_Distribution.jpg
│
└── screenshots/
    ├── Logistic.png
    └── Random_forest.png
```

---

## 🚀 How to Run the Project

### Step 1: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Step 2: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 3: Open Notebook

```text
volunteer.ipynb
```

### Step 4: Run All Cells

Execute all notebook cells sequentially to reproduce the results.

---

## 🎯 Project Outcome

The project successfully:

* Processed volunteer data
* Encoded categorical and skill-based features
* Built multiple Machine Learning models
* Evaluated model performance
* Compared classification algorithms
* Generated useful visualizations

Random Forest Classifier achieved the highest accuracy of **76.92%** and was selected as the final model.

---

## 📚 Learning Outcomes

This project demonstrates:

* Data Preprocessing
* Feature Engineering
* Label Encoding
* MultiLabelBinarizer Encoding
* Classification Algorithms
* Logistic Regression
* Random Forest Classification
* Model Evaluation
* Data Visualization
* Machine Learning Workflow

---

## 📄 Project Information

**Project Name:** NayePankh Volunteer Matching

**Project Type:** Multi-Class Classification

**Language:** Python

**Framework:** Scikit-Learn

**Development Environment:** Jupyter Notebook

**Dataset Size:** 64 Records

**Best Model:** Random Forest Classifier

**Best Accuracy:** 76.92%

---

## 📌 Conclusion

This project demonstrates how Machine Learning can be used to classify volunteers into suitable organization categories based on demographic details, availability, location, and skills. Multiple classification models were trained and evaluated, with Random Forest Classifier achieving the highest accuracy of 76.92%. The project provides practical experience in data preprocessing, feature engineering, model building, evaluation, and visualization.

---

## 📄 License

This project is intended for educational and academic purposes.

---

### 👨‍💻 Developed By

**Shiva Ram**

GitHub: https://github.com/shivarams890-png

---

**Project Status:** ✅ Completed
