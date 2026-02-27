<div align="center">

# 🛡️ SpamShield AI — Email Spam Classifier

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](../LICENSE)

> _Classify email & SMS messages as **Spam** or **Not Spam** in real time using NLP and Machine Learning._

</div>

---

## 📸 Screenshots

<div align="center">

### 🏠 Home Page

<img src="../screenshots/home-page.png" alt="Home Page" width="90%"/>

<br/><br/>

### 🔍 Spam Classifier

<img src="../screenshots/classifier.png" alt="Classifier" width="90%"/>

</div>

---

## ✨ Features

- 🔎 **Real-Time Spam Detection** — Instant spam/ham prediction
- 🔐 **User Authentication** — Sign-up & sign-in with SQLite
- 🎨 **Responsive UI** — Bootstrap 4 + custom CSS
- 🌗 **Dark / Light Mode** — Theme toggle on classifier page
- 🧠 **NLP Pipeline** — Tokenize → Stem → TF-IDF
- ⚡ **Pre-trained Model** — Multinomial Naive Bayes
- 🗄️ **Zero-Config DB** — SQLite, no setup needed

---

## 🛠️ Tech Stack

|       Layer       |               Technology                |
| :---------------: | :-------------------------------------: |
|    **Backend**    |             Python 3, Flask             |
|   **Frontend**    |  HTML5, CSS3, JavaScript, Bootstrap 4   |
|   **ML / NLP**    | scikit-learn, NLTK, TF-IDF, Naive Bayes |
|   **Database**    |            SQLite (built-in)            |
| **Serialization** |       Pickle (model & vectorizer)       |

---

## 🚀 Quick Start

```bash
git clone https://github.com/Kris-gadara/SpamShield-AI.git
cd SpamShield-AI/Spam-Email-Classification
pip install flask nltk scikit-learn
python app.py
```

Open **http://127.0.0.1:5000/** 🎉

---

## 📊 Dataset

Trained on the **[SMS Spam Collection](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)** — 5,572 labeled messages (ham/spam).

---

## 👤 Author

**Kriskumar Gadara** — [@Kris-gadara](https://github.com/Kris-gadara)

---

## 📜 License

MIT License — free to use, modify, and distribute.

---

> 📌 _See the [main README](../README.md) for the full project documentation._
