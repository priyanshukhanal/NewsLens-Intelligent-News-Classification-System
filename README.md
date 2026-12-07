
# NewsLens – Intelligent News Classification System

NewsLens is a Machine Learning and Natural Language Processing (NLP) project that automatically classifies news articles into different categories.

The system takes a news headline and short description as input and predicts its category, such as Politics, Sports, Business, Entertainment, and more.

## Project Objectives

- Automatically classify news articles into different categories.
- Reduce the time needed to organize news articles manually.
- Explore and understand news data using EDA.
- Train and compare different machine learning models.
- Build a simple web application for news classification.

## Dataset

We use the **News Category Dataset by Rishabh Misra**.

- Source: [Kaggle – News Category Dataset](https://www.kaggle.com/datasets/rmisra/news-category-dataset)
- Size: Approximately 210,000 articles.
- Original Categories: 42.
- Input Features: `headline` and `short_description`.
- Target Variable: `category`.

Each row represents one news article.

## Machine Learning Models

We plan to compare the following models:

| Model | Purpose |
|---|---|
| Multinomial Naive Bayes | Classifies text using word frequencies and probabilities. |
| Logistic Regression | Learns relationships between words and news categories. |
| Linear SVM | Separates different news categories using text features. |

### Feature Extraction

We use **TF-IDF (Term Frequency–Inverse Document Frequency)** to convert text into numerical values that machine learning models can understand.

### Model Evaluation

Our main evaluation metric is **Macro F1-score** because the dataset contains different numbers of articles in different categories.

We will also evaluate:
- Accuracy
- Precision
- Recall
- Confusion Matrix

## Project Structure

```text
NewsLens/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── data/
│   └── news_dataset.csv
│
├── notebooks/
│   ├── data_exploration.ipynb
│   └── model_training.ipynb
│
├── models/
│   └── news_classifier.joblib
│
├── templates/
│   ├── index.html
│   └── result.html
│
└── static/
    └── style.css
```

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF
- Flask
- HTML and CSS
- Joblib
- Jupyter Notebook

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/NewsLens.git
```

### 2. Open the Project Folder

```bash
cd NewsLens
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For macOS/Linux:

```bash
source venv/bin/activate
```

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## How to Use

1. Open the NewsLens web application.
2. Enter a news headline.
3. Enter a short description.
4. Click the Predict button.
5. The system displays the predicted news category.

## Project Team

| Member | Role |
|---|---|
| Priyanshu Khanal | Coordinator and Research Lead |
| Sandhya Paudel | Data and EDA Lead |
| Shobhit Devkota | Modelling Lead |
| Aashutosh Chaudhary | Evaluation and Statistics Lead |

## Future Improvements

- Improve classification accuracy.
- Support more news categories.
- Add confidence scores to predictions.
- Improve the web interface.
- Support longer news articles.

## Project Status

This project is currently under development.

## License

Dataset usage follows the licence and terms provided by its original source. The project code licence will be specified separately.
