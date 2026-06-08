# CodeAlpha_IrisFlowerClassification

## Project Overview
This project is part of the CodeAlpha Data Science Internship. The goal is to build a machine learning model to classify Iris flowers into three species: *Setosa*, *Versicolor*, and *Virginica*, based on their sepal and petal measurements.

## Dataset Information
The dataset used is the famous Iris dataset, containing 150 records with the following features:
- `Id`: Unique identifier for each flower
- `SepalLengthCm`: Length of the sepal in cm
- `SepalWidthCm`: Width of the sepal in cm
- `PetalLengthCm`: Length of the petal in cm
- `PetalWidthCm`: Width of the petal in cm
- `Species`: Target variable (Iris-setosa, Iris-versicolor, Iris-virginica)

## Technologies Used
- **Python 3.x**
- **Pandas & Numpy** for data manipulation
- **Matplotlib & Seaborn** for data visualization
- **Scikit-learn** for machine learning models
- **Jupyter Notebook** for interactive execution

## Installation Steps
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/CodeAlpha_IrisFlowerClassification.git
   ```
2. Navigate to the project directory:
   ```bash
   cd CodeAlpha_IrisFlowerClassification
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Iris_Classification.ipynb
   ```

## Results
Three machine learning models were trained and compared:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

All models achieved excellent accuracy due to the clean and distinct nature of the dataset. The Random Forest Classifier was selected as the final model for generating the Classification Report and Confusion Matrix.

## Screenshots
*(Add screenshots of your EDA pairplot and confusion matrix inside the `screenshots/` folder and link them here)*
- `screenshots/pairplot.png`
- `screenshots/confusion_matrix.png`

## Future Scope
- Deploy the model using Flask or Streamlit to create a simple web application where users can input measurements and get the predicted species.
- Apply cross-validation techniques for more robust model evaluation.

## Author
Ritesh Pawar  
Data Science Intern at CodeAlpha
