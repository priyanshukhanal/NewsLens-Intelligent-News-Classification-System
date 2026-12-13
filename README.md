# NewsLens - Intelligent News Classification System

Group 2 project for the Statistics for Data Analysis course.

NewsLens reads the headline and short description of a news article and predicts its category. An editor can use it to send articles to the right section and to flag articles where the model is not sure.

## Team

| Role | Member | Work |
|---|---|---|
| R1 Coordinator and Research Lead | Priyanshu Khanal | project management, research, data finding, GitHub |
| R2 Data and EDA Lead | Sandhya Paudel | data cleaning and exploration |
| R3 Modelling Lead | Shobhit Devkota | building and training the models |
| R4 Evaluation and Statistics Lead | Aashutosh Chaudhary | model evaluation and statistical tests |

## Research question

How accurately can machine learning models predict the category of a news article using its headline and short description, and which model performs the best?

## Dataset

- Name: News Category Dataset by Rishabh Misra (HuffPost headlines, 2012 to 2022)
- Source: https://www.kaggle.com/datasets/rmisra/news-category-dataset
- Licence: CC BY 4.0
- Size: 209,527 articles, 6 columns (link, headline, category, short_description, authors, date), 42 categories
- We use 6 categories: POLITICS, ENTERTAINMENT, BUSINESS, SPORTS, TRAVEL and FOOD & DRINK. After cleaning, 80,058 articles are left.
- Only the headline and short description are used as features.

The dataset file is large, so it is not included in this repository. Download it from Kaggle and put it in the project folder.

## Task

Supervised multi-class text classification.

## Method

1. Data cleaning: join headline and description, lowercase, remove links, symbols and numbers, remove exact duplicates and texts with conflicting categories.
2. Split: 70 percent training, 15 percent validation, 15 percent test (stratified). The test set is used only once, at the end.
3. Features: TF-IDF with single words and word pairs, stop words removed.
4. Models: a majority-class baseline, Multinomial Naive Bayes, Logistic Regression and Linear SVM.
5. Class imbalance: handled with class weights (Politics is 44 percent of the data, Sports is 6 percent).
6. Model selection: settings and the best model are chosen with the validation set.
7. Evaluation: accuracy, macro precision, macro recall and macro F1 (the main metric), confusion matrix and error analysis.

## Hypotheses and tests

- Hypothesis A: the median headline length is the same in all six categories. Tested with the Kruskal-Wallis test, and rejected (H = 8,293, p < 0.001, epsilon squared = 0.10).
- Hypothesis B: the best model is not better than the baseline. Tested with a McNemar test and a bootstrap confidence interval for the macro F1 difference, and rejected.
- Extra test: Linear SVM against Logistic Regression (McNemar, two-sided).

## Results

| Model | Validation macro F1 | Test accuracy | Test macro F1 |
|---|---|---|---|
| Baseline (majority class) | 0.1022 | 0.4422 | 0.1022 |
| Multinomial Naive Bayes | 0.8423 | 0.8686 | 0.8385 |
| Logistic Regression | 0.8534 | 0.8848 | 0.8535 |
| Linear SVM (best) | 0.8615 | 0.8929 | 0.8620 |

- The easiest category is POLITICS (F1 0.931) and the hardest is BUSINESS (F1 0.735), which is often confused with POLITICS.
- Extra experiments: class weights help Naive Bayes a lot and the other two models only a little. A larger C and fewer features did not improve the validation score.
- On later articles (2017 or later), a model trained only on 2016 or earlier had lower accuracy (0.886) than the normal model (0.914).

Numbers can differ slightly in the last decimals on another computer or library version.

## Limitations

- Only 6 of the 42 categories are used, so the scores are valid only for these six.
- The data comes from one website (HuffPost) and the topic mix changes over the years.
- Only the headline and short description are used, not the full article.
- TF-IDF counts words and does not understand meaning.
- All models overfit a little (training macro F1 is about 0.98, test is about 0.86).
- Only exact duplicates were removed.

## Future work

- Use more categories and cross-validation.
- Try other ways to balance the classes, such as oversampling.
- Try a multi-label model and a transformer model such as DistilBERT.

## How to run

Requirements: Python 3.9 or newer.

```
pip install pandas numpy matplotlib seaborn scipy scikit-learn ipykernel
```

1. Download `News_Category_Dataset_v3.json` from Kaggle and put it in the project folder.
2. Open `NewsLens_Group2_Final.ipynb` in VS Code, Jupyter or Google Colab.
3. In the loading cell, set `FOLDER` to the folder that contains the JSON file.
4. Run all cells from top to bottom. It takes about 5 to 15 minutes.

## Project files

```
NewsLens_Group2_Final.ipynb   the full notebook (EDA, models, evaluation, tests)
README.md                     this file
```

## Acknowledgements

Dataset: Rishabh Misra, News Category Dataset (CC BY 4.0).