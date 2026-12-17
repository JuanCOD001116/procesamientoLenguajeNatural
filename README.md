# 🧠 NLP with Linguistic Feature Engineering (spaCy)

**Two text classifiers built without Bag-of-Words or TF-IDF — only from linguistic features extracted with spaCy: a sentiment classifier for Spanish tech texts and a clickbait detector for English headlines.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## Why linguistic features?

Most text classifiers treat words as tokens to count. This project asks a different question: **how far can you get by modeling the structure of language itself** — who does what to whom, how words are formed and even how they sound?

## 1. Sentiment classifier for Spanish technology texts

- 3-class sentiment (positive / neutral / negative) on a 1,500-sentence dataset about technology.
- **Actor – Action – Receiver** features extracted from the **spaCy dependency tree**, combined with a custom domain sentiment lexicon.
- Benchmarked **25+ models with LazyPredict**, then tuned a **Random Forest with GridSearchCV** (5-fold cross-validation, F1-macro).
- Model serialized with **joblib** for inference (`modelo_sentimientos_tech.joblib`).

## 2. Clickbait detector for English headlines

- Fed only with **phonological, morphological, syntactic and semantic** features (no word counts).
- Phonological features via IPA transcription (`eng-to-ipa`), semantic polarity with TextBlob.
- **Feature-importance analysis:** morphology carried much more signal than syntax (**32.7% vs. 9.7%**).
- Error analysis with **displaCy** visualizations, plus a proposed design to scale inference to **one million requests per second**.

## Repository contents

| File | Description |
|---|---|
| `Práctica_Unidad_1.ipynb` | Full notebook: feature extraction, modeling, evaluation and error analysis |
| `sentiment_tech_1500.csv` | Spanish tech-sentiment dataset |
| `lexicon_sentiment_tech*.csv` | Domain sentiment lexicons (base and extended) |
| `clickbait_data.csv` | English headlines labeled as clickbait / not clickbait |
| `modelo_sentimientos_tech.joblib` | Trained sentiment model |

## Run it

```bash
pip install spacy scikit-learn lazypredict textblob eng-to-ipa pandas seaborn joblib jupyter
python -m spacy download es_core_news_sm
python -m spacy download en_core_web_sm
jupyter notebook Práctica_Unidad_1.ipynb
```

---

*Natural Language Processing course — Systems Engineering, Universidad de Antioquia.*
