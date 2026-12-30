# Fake News Detection Using NLP and Machine Learning

## Project Overview

Fake News Detection is a Natural Language Processing (NLP) and Machine Learning project that identifies whether a news article is **Real or Fake** based on its textual content.

The project implements and compares four traditional Machine Learning algorithms and one Deep Learning model (BERT) to evaluate their performance in detecting fake news.

## Objectives

- Identify fake and genuine news articles using text classification.
- Apply NLP techniques for text preprocessing and feature extraction.
- Compare different Machine Learning algorithms.
- Evaluate model performance using standard evaluation metrics.
- Build an interactive prediction system for testing news text.

## Dataset

The project uses the Fake and Real News Dataset obtained from Kaggle.

The dataset contains two files:

- `Fake.csv` – Contains fake news articles.
- `True.csv` – Contains genuine news articles.

**Dataset statistics:**

| Description | Records |
|---|---:|
| Fake News | 23,481 |
| Real News | 21,417 |
| Total | 44,898 |

## Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn
- NLTK
- Matplotlib and Seaborn
- PyTorch
- Hugging Face Transformers
- BERT (bert-base-uncased)

## Machine Learning Models

The following five models were implemented:

1. Logistic Regression
2. Naive Bayes
3. Support Vector Machine (SVM)
4. Random Forest Classifier
5. BERT (Bidirectional Encoder Representations from Transformers)

## Methodology

1. Dataset Collection – Load fake and real news datasets.
2. Data Preprocessing – Clean text, remove unnecessary characters and prepare the news content.
3. Feature Extraction – Apply TF-IDF for traditional ML models.
4. Model Training – Train four ML algorithms and fine-tune BERT.
5. Model Evaluation – Compare accuracy, precision, recall and F1-score.
6. Prediction – Test new news articles using the trained models.

## Model Performance

The following results were obtained from the project experiments:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 98.35% |
| Naive Bayes | 92.95% |
| SVM | 99.21% |
| Random Forest | 99.64% |
| BERT | 96.45% |

**Best Performing Model:** Random Forest Classifier with 99.64% accuracy.

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Project Structure

```text
Fake_News_Detection/
│
├── FakeNewsDetection.ipynb
├── README.md
├── a1_True (1).zip
├── a2_Fake (1).zip
│
└── dataset/
    └── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/Kalpesh-Nayak/Fake_News_Detection.git
```

2. Open Google Colab.

3. Upload `FakeNewsDetection.ipynb`.

4. Extract the dataset ZIP files and upload the CSV files to the Colab environment.

5. Run the notebook cells in sequential order.

6. Use the prediction section to enter news text and select a model.

## Future Enhancements

- Develop a web-based application for real-time fake news detection.
- Integrate additional NLP and Deep Learning models.
- Improve prediction performance using larger and more diverse datasets.
- Deploy the application for public use.

## Author

**Kalpesh Nayak**

B.Tech – Computer Science and Engineering

GitHub: [Kalpesh-Nayak](https://github.com/Kalpesh-Nayak)

---

*This project was developed as an academic project to explore Natural Language Processing and Machine Learning techniques for fake news classification.*
