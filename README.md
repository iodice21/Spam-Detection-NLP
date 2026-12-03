# Spam-Detection-NLP
Python Machine Learning pipeline for spam detection using NLP and TF-IDF vectorization. Comparison between Naive Bayes, SVM, and Random Forest models with confusion matrix analysis and live prediction testing.

# Spam-Detection-NLP / Rilevamento Spam con NLP

[English Version](#english-version) | [Versione Italiana](#versione-italiana)

---

<a name="english-version"></a>
## English Version

# Spam Detection using Natural Language Processing and Machine Learning

Official repository for the Spam Classification and Text Mining project in Python.

* **Candidate:** Antonio Iodice (Student ID: 213260)

### Project Overview
Binary classification pipeline to distinguish legitimate messages ("ham") from spam using the Spam Collection dataset (~5,000 messages, 87% ham vs. 13% spam). The workflow covers text preprocessing (punctuation/noise removal, NLTK stop-word filtering, and TF-IDF vectorization on an 80/20 train-test split) and compares Multinomial Naive Bayes, Support Vector Machine (linear kernel), and Random Forest.

### Key Results and Evaluation
* **Model Comparison:** Evaluated using Precision, Recall, F1-Score, and Accuracy (SVM reaching 98.16%, Random Forest 96.71%, and Naive Bayes 96.03% in the report evaluation).
* **Confusion Matrix and Live Testing:** Analyzes false positives vs. false negatives on the test set, includes WordClouds for spam and ham messages, and provides a live prediction test script (`spam_detection.py`).

<a name="versione-italiana"></a>

# Rilevamento Spam tramite Elaborazione del Linguaggio Naturale e Machine Learning

## Panoramica del Progetto
Pipeline di classificazione binaria per distinguere messaggi legittimi ("ham") e spam sul dataset Spam Collection (~5.000 messaggi, 87% ham e 13% spam). Il flusso include preprocessing del testo (rimozione punteggiatura/rumore, eliminazione stop-word con NLTK e vettorizzazione TF-IDF su split 80/20 train-test) e confronta Multinomial Naive Bayes, Support Vector Machine (kernel lineare) e Random Forest.

## Risultati Principali e Valutazione
* **Confronto tra Modelli:** Valutazione tramite Precision, Recall, F1-Score e Accuracy (con SVM al 98,16%, Random Forest al 96,71% e Naive Bayes al 96,03% nella valutazione del report).
* **Matrice di Confusione e Test in Tempo Reale:** Analisi di falsi positivi e falsi negativi sul test set, generazione di WordCloud per classi spam e ham e test interattivo di predizione tramite `spam_detection.py`.

### Repository Structure
```text
├── docs/                # Technical project report (PDF)
├── data/                # Dataset file (spam.csv)
├── scripts/             # Python ML pipeline script (spam_detection.py)
└── README.md            # Project documentation
