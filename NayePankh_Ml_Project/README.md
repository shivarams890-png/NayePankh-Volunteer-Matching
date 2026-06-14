# 🤝 NayePankh Volunteer Matching ML Project

## 📋 Project Contents

This project contains:
- `Volunteer-match.csv`: the dataset with volunteer records
- `volunteer.ipynb`: a Jupyter notebook that loads the dataset, preprocesses it, trains models, and saves plots
- `charts/`: generated visualization images
- `screenshots/`: saved model output screenshots

---

## 📊 Dataset

### File
`Volunteer-match.csv`

### Columns
- Volunteer Name
- Age
- Gender
- Skills
- Availability
- Location
- Type of Organization

### Records
- 64 volunteer records
- 3 organization classes:
  - Healthcare
  - Youth Development
  - Pet and Animal Service

### Actual use in notebook
The notebook uses these input features:
- `Age`
- `Gender`
- `Availability`
- `Location`

The target column is:
- `Type of Organization`

The `Skills` column is present in the dataset but is not used by the notebook.

---

## 🔧 Libraries Used

The notebook uses these Python libraries:
- `pandas`
- `scikit-learn`
- `matplotlib`

---

## 🧠 Modeling Pipeline in `volunteer.ipynb`

1. Load `Volunteer-match.csv` with `pandas`
2. Encode categorical fields with `LabelEncoder`
   - `Gender`
   - `Availability`
   - `Location`
   - `Type of Organization`
3. Select features: `Age`, `Gender`, `Availability`, `Location`
4. Split data into train/test sets
5. Train and evaluate:
   - `LogisticRegression`
   - `RandomForestClassifier`
6. Save plots as JPEG images in `charts/`

---

## 📁 Project Structure

```
NayePankh_ML_Project/
├── README.md
├── Volunteer-match.csv
├── volunteer.ipynb
├── charts/
│   ├── Accuracy_comparasion_Graph.jpg
│   ├── Distribution_graph.jpg
│   └── Gender_Distribution.jpg
└── screenshots/
    ├── logistic.png
    └── random_forest.png
```

---

## 🚀 How to Open the Project

1. Open `volunteer.ipynb` in Jupyter Notebook or JupyterLab.
2. Run the notebook cells in order.

> Note: This project does not include a `requirements.txt` file in the current folder.

- Good visualization of results

### Challenges ❌
- **Low Overall Accuracy** (~38% best case)
  - Small dataset size (64 records)
  - Limited feature engineering
  - Class imbalance handling not implemented

- **Unused Features**
  - Skills column contains valuable text data (not processed)
  - Could improve predictions with NLP/text mining

- **No Hyperparameter Tuning**
  - Default parameters used
  - Potential for GridSearchCV optimization

---

## 🔮 Future Improvements

### 1. Dataset Expansion
- Collect more volunteer records (target: 500-1000+)
- Reduces overfitting and improves generalization

### 2. Feature Engineering
- Extract keywords from "Skills" column using TF-IDF
- Create skill-based feature vectors
- Use word embeddings (Word2Vec, BERT)

### 3. Handle Class Imbalance
- Implement SMOTE (Synthetic Minority Oversampling)
- Use class weights in model: `class_weight='balanced'`

### 4. Advanced Models
- Try XGBoost, SVM, or Gradient Boosting
- Implement Neural Networks (Deep Learning)
- Ensemble methods combining multiple models

### 5. Hyperparameter Optimization
```python
from sklearn.model_selection import GridSearchCV

params = {
    'n_estimators': [50, 100, 200, 300],
    'max_depth': [5, 10, 15, None],
    'min_samples_split': [2, 5, 10]
}
```

### 6. Model Evaluation
- Implement K-fold cross-validation
- Generate ROC curves and AUC scores
- Confusion matrix heatmaps
- Per-class precision and recall

### 7. Preprocessing Enhancements
- Feature scaling (StandardScaler/MinMaxScaler)
- Feature normalization
- Outlier detection and handling

---

## 📝 Dependencies

```
pandas>=1.3.0
numpy>=1.21.0
scikit-learn>=0.24.0
matplotlib>=3.4.0
seaborn>=0.11.0
jupyter>=1.0.0
```

Install with:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

---

## 📞 Project Information

**Project Name**: NayePankh Volunteer Matching  
**Type**: Classification (Multi-class)  
**Framework**: scikit-learn  
**Language**: Python 3  
**Platform**: Jupyter Notebook  

**Dataset Size**: 64 records  
**Classes**: 3 (Healthcare, Youth Development, Pet & Animal Service)  
**Best Model**: Random Forest Classifier (38.46% accuracy)

---

## 🎓 Learning Outcomes

This project demonstrates:
- Data preprocessing and feature engineering
- Implementation of multiple classification algorithms
- Model evaluation using various metrics (Accuracy, F1-Score, Confusion Matrix)
- Data visualization with matplotlib
- Jupyter notebook workflow for ML projects

---

## 📌 Notes

- The notebook contains all code, analysis, and results in one place
- All visualizations are saved in the `charts/` and `screenshots/` folders
- Results are reproducible with `random_state=42` set in models
- This is a learning/prototype project - production deployment would require further optimization

---

## 🤝 Contributing

To improve this project:
1. Expand the dataset with more volunteer records
2. Implement advanced feature engineering
3. Test additional algorithms
4. Optimize hyperparameters
5. Deploy as a web application

---

## 📄 License

This project is open for educational and research purposes.

---

## ✨ Thank You!

For questions or suggestions, please review the Jupyter notebook for detailed implementation and results.

**Happy Learning!** 🚀

---

*Last Updated: June 2026*  
*Project Status: ✅ Prototype - Ready for Enhancement*
