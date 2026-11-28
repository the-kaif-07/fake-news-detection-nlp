# fake-news-detection-nlp
An NLP project comparing models to classify news articles as Fake or Real
# Fake News Detection using NLP

An educational NLP project comparing machine learning models that classify news articles as Fake or Real.

## Dataset

This project uses the ISOT Fake and Real News dataset. Download `Fake.csv` and `True.csv`, then place both files in the same folder as the notebook.

- [Fake.csv](https://raw.githubusercontent.com/Reinforz/Fake-News-detection-with-ISOT-Dataset/main/Fake.csv)
- [True.csv](https://raw.githubusercontent.com/Reinforz/Fake-News-detection-with-ISOT-Dataset/main/True.csv)
- [ISOT dataset notes](https://onlineacademiccommunity.uvic.ca/isot/wp-content/uploads/sites/7295/2023/02/ISOT_Fake_News_Dataset_ReadMe.pdf)

The dataset files are not included in this repository.

## Methods

The notebook combines the article title and text, removes exact duplicate rows, converts text to TF-IDF features, and compares Logistic Regression, Multinomial Naive Bayes, and Linear SVM using an 80/20 train-test split.

## Test Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Linear SVM | 0.9966 | 0.9966 |
| Logistic Regression | 0.9895 | 0.9895 |
| Multinomial Naive Bayes | 0.9589 | 0.9588 |

## Notebook

Open `Fake News Detection.ipynb` for the complete workflow and sample prediction.

## Limitations

These scores show how well the models reproduce labels in this dataset; they do not verify whether a news claim is true. The dataset may contain source and writing-style patterns, and the random test split uses the same dataset. Performance on new topics or sources may be much lower. This project is for educational use only and is not a fact-checking tool.
