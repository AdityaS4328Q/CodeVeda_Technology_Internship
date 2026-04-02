# Codveda Data Science Internship

Welcome to my Data Science and Machine Learning portfolio! This repository contains the projects and tasks I completed during my Data Science Internship at **Codveda**. The tasks range from foundational machine learning and exploratory data analysis to advanced Natural Language Processing (NLP) and Deep Learning.

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Data Manipulation & Analysis:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (Regression, Classification, Ensembles)
* **Deep Learning:** TensorFlow, Keras
* **Natural Language Processing:** NLTK, Regular Expressions (Regex)
* **Data Visualization:** Matplotlib, Seaborn

---

## 📂 Project Breakdown

### Level 1: Foundational Machine Learning
**Task 2: Regression Modeling (House Prices)**
* **Objective:** Predict continuous target variables using historical data.
* **Concepts Applied:** Handled missing values, performed exploratory data analysis (EDA), and built a Regression model.
* **Evaluation:** Evaluated model performance using regression-specific metrics like Mean Absolute Error (MAE) and R-squared ($R^2$) to measure variance explanation and prediction distance.

**Task 3: Exploratory Data Analysis & Feature Engineering**
* **Objective:** Extract meaningful insights and prepare raw datasets for algorithmic training.
* **Concepts Applied:** Data cleaning, handling outliers, categorical encoding, and feature correlation analysis to identify the strongest predictors for machine learning models.

---

### Level 2: Advanced Classification
**Task 2: Multiclass Classification & Model Comparison (Iris Dataset)**
* **Objective:** Build a classification model to predict flower species based on biological measurements.
* **Implementation:** * Preprocessed data using `StandardScaler` (strictly transforming test data separately to prevent data leakage).
  * Built and trained a **Logistic Regression** model and a **Random Forest Classifier** to establish a baseline comparison. Both models successfully converged with 100% accuracy on the highly linear test set.
* **Evaluation:** Transitioned from regression metrics to classification metrics, utilizing Accuracy, Precision, Recall, and Confusion Matrices. 
* **Advanced Metrics:** Implemented the One-vs-Rest (OvR) multiclass strategy to compute and plot the **ROC Curve**, achieving a perfect Area Under the Curve (AUC) of 1.0.

---

### Level 3: Advanced AI (NLP & Deep Learning)
**Task 2: Natural Language Processing (Sentiment Analysis)**
* **Objective:** Classify unstructured textual data into sentiment categories (Positive, Negative, Neutral).
* **Implementation:** * **Data Cleaning:** Distilled 191 fragmented, dirty sentiment labels down into 3 core categories.
  * **Text Preprocessing:** Utilized `nltk` and `re` to lowercase text, strip punctuation, remove standard English stopwords, and lemmatize words to their root dictionary forms.
  * **Vectorization:** Converted the cleaned text corpus into a mathematical matrix using **TF-IDF Vectorization** (`max_features=5000`), penalizing overly frequent words.
  * **Modeling:** Trained a **Multinomial Naive Bayes** classifier.
* **Insights:** The model achieved ~71% accuracy. The classification report highlighted the challenges of class imbalance, where the model achieved 95% recall on the majority class but struggled with the underrepresented minority class.

**Task 3: Neural Networks & Deep Learning (Customer Churn)**
* **Objective:** Build a feed-forward neural network to predict customer churn using structured telecommunications data.
* **Implementation:** * **Preprocessing:** Transformed boolean/categorical targets into integers and dropped non-predictive cardinal features (like Area Codes). Applied rigid feature scaling.
  * **Architecture:** Constructed a Keras `Sequential` model utilizing Dense hidden layers (32 and 16 neurons) with `relu` activation, and a final output neuron with `sigmoid` activation for binary probability calculation.
  * **Compilation:** Utilized the `adam` optimizer and `binary_crossentropy` loss function.
* **Insights:** The model was trained over 50 epochs with a batch size of 32, achieving an impressive **~93% Validation Accuracy**. By graphing the training history, I successfully identified the threshold of mild overfitting around Epoch 15, providing clear direction for future model tuning (e.g., implementing Dropout layers or Early Stopping).

---

## 💡 Key Takeaways
Throughout this internship, I developed a strong intuition for the end-to-end data science pipeline. I learned that model building is only a fraction of the job; rigorous data inspection, preventing data leakage during scaling, handling class imbalances, and mathematically interpreting evaluation metrics (like why R-squared fails in classification) are what truly drive actionable AI solutions.

## 🚀 How to Run
1. Clone the repository: `git clone [Your Repository URL Here]`
2. Ensure you have the required libraries installed (`pip install pandas scikit-learn tensorflow nltk matplotlib seaborn`).
3. Run the individual Jupyter Notebooks (`.ipynb`) sequentially to view the data pipelines and model outputs.
