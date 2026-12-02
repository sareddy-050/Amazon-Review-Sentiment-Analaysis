# 💬 Amazon Review Sentiment Analysis Using NLP & Machine Learning

## 📌 Project Overview

Amazon Review Sentiment Analysis is a Machine Learning project that uses Natural Language Processing (NLP) to analyze customer product reviews and classify them into three sentiment categories:

- 😊 Positive
- 😞 Negative
- 😐 Neutral

The main objective of this project is to automatically understand customer opinions from product reviews. Instead of manually analyzing thousands of reviews, this application predicts the sentiment of a review using a trained Machine Learning model.

The project uses TF-IDF for text vectorization and Linear Support Vector Machine (SVM) for sentiment classification. An interactive web application is developed using Streamlit.

## 🎯 Project Objectives

- Automatically classify customer reviews into positive, negative, and neutral sentiments.
- Understand customer opinions and product satisfaction.
- Reduce the time required for manual review analysis.
- Apply NLP techniques to process textual data.
- Build an interactive sentiment prediction application.

## ✨ Key Features

- **Sentiment Classification:** Classifies reviews into Positive, Negative, and Neutral categories.
- **Text Preprocessing:** Cleans and prepares raw customer reviews.
- **TF-IDF Vectorization:** Converts textual data into numerical features.
- **Multiple ML Algorithms:** Compares different Machine Learning algorithms.
- **Model Selection:** Selects the best-performing model using cross-validation.
- **Interactive Interface:** Provides a user-friendly Streamlit application.
- **Real-Time Prediction:** Allows users to enter reviews and obtain sentiment predictions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning and model evaluation |
| NLP | Text processing and sentiment analysis |
| TF-IDF | Text feature extraction |
| Linear SVM | Sentiment classification |
| Joblib | Saving and loading the trained pipeline |
| Streamlit | Web application development |
| Jupyter Notebook | Data analysis and model development |

## 📂 Dataset Description

The project uses an Amazon customer review dataset containing 1,440 records.

The dataset includes the following columns:

| Column | Description |
|---|---|
| title | Title of the customer review |
| rating | Customer rating from 1 to 5 |
| body | Detailed customer review |

### Sentiment Label Creation

The original numerical ratings are converted into three sentiment categories.

| Rating | Sentiment |
|---|---|
| 1–2 | Negative |
| 3 | Neutral |
| 4–5 | Positive |

### Sentiment Distribution

| Sentiment | Number of Reviews |
|---|---:|
| Positive | 729 |
| Negative | 512 |
| Neutral | 199 |
| **Total** | **1,440** |

## ⚙️ Project Workflow

### 1. Data Collection
Collected Amazon customer reviews containing review titles, ratings, and review descriptions.

### 2. Data Preprocessing
Performed text preprocessing operations:

- Combined review title and description.
- Handled missing values.
- Removed HTML tags.
- Replaced URLs with a special token.
- Converted text into lowercase.
- Normalized extra whitespace.

### 3. Sentiment Labeling
Converted numerical ratings into Positive, Negative, and Neutral sentiment categories.

### 4. Feature Extraction
Applied TF-IDF (Term Frequency–Inverse Document Frequency) to convert textual reviews into numerical features.

The vectorizer uses:
- Unigrams and Bigrams.
- Minimum document frequency of 2.
- Maximum document frequency of 95%.
- Sublinear term frequency scaling.

### 5. Model Training

Experimented with three Machine Learning algorithms:

- Logistic Regression
- Linear Support Vector Machine (SVM)
- Multinomial Naive Bayes

### 6. Model Evaluation
Used 5-Fold Stratified Cross-Validation and Macro F1 score to compare the models.

### 7. Model Deployment
Selected Linear SVM, saved the complete TF-IDF and classification pipeline using Joblib, and integrated it into a Streamlit application.

## 🤖 Machine Learning Model Comparison

The following algorithms were evaluated:

| Algorithm | Cross-Validation Macro F1 |
|---|---:|
| Linear SVM | 0.6340 |
| Logistic Regression | 0.6149 |
| Multinomial Naive Bayes | 0.5952 |

**Selected Model: Linear Support Vector Machine (Linear SVM)**

Linear SVM achieved the highest cross-validation Macro F1 score among the evaluated algorithms.

## 📊 Model Performance

The final Linear SVM model achieved the following test results:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 78.82% |
| Macro F1 Score | 63.42% |

### Classification Report

| Sentiment | Precision | Recall | F1 Score |
|---|---:|---:|---:|
| Negative | 0.78 | 0.85 | 0.82 |
| Neutral | 0.33 | 0.15 | 0.21 |
| Positive | 0.84 | 0.92 | 0.88 |

The model performs better on positive and negative reviews, while neutral sentiment classification has scope for improvement.

## 📁 Project Structure

```text
Amazon-Review-Sentiment-Analaysis/
│
├── dataset (1).xlsx
│
├── sentiment_analysis.ipynb
│
├── sentiment_pipeline.joblib
│
├── sentimentapp.py
│
└── README.md
```

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/sareddy-050/Amazon-Review-Sentiment-Analaysis.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Amazon-Review-Sentiment-Analaysis
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy scikit-learn streamlit joblib openpyxl
```

### Step 4: Run the Streamlit Application

```bash
streamlit run sentimentapp.py
```

### Step 5: Access the Application

Open the local URL displayed in your terminal to access the sentiment analysis application.

Enter an Amazon product review and click the **Analyze Sentiment** button to view the predicted sentiment.

## 📌 Sample Predictions

| Customer Review | Expected Sentiment |
|---|---|
| Excellent product with amazing quality | Positive |
| Very poor quality and completely disappointed | Negative |
| The product is okay and works as expected | Neutral |

*These are illustrative examples. Actual predictions depend on the trained model.*

## 🔍 Applications

- E-commerce customer feedback analysis.
- Product satisfaction monitoring.
- Customer opinion analysis.
- Review classification.
- Business decision-making.
- Customer experience improvement.

## 🔮 Future Enhancements

- Improve neutral sentiment classification.
- Increase dataset size and diversity.
- Handle sarcasm and mixed sentiment.
- Explore advanced NLP models such as BERT.
- Add sentiment distribution visualizations.
- Integrate real-time Amazon review data where permitted.
- Deploy the application on a cloud platform.

## 👨‍💻 Author

**Sareddy Amarnatha Reddy**

GitHub: https://github.com/sareddy-050

## 🏁 Conclusion

This project demonstrates the application of Natural Language Processing and Machine Learning in analyzing customer opinions.

By combining TF-IDF vectorization with Linear SVM, the system can automatically classify Amazon product reviews into Positive, Negative, and Neutral sentiments.

The Streamlit interface makes the solution easy to use and demonstrates how Machine Learning models can be integrated into real-world applications.

⭐ If you find this project useful, consider giving it a star!
