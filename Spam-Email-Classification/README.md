# SpamShield AI — Email Spam Classifier

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.x-lightgrey?logo=flask)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikitlearn)
![License](https://img.shields.io/badge/License-MIT-green)

> A machine-learning-powered web application that classifies email/SMS messages as **Spam** or **Not Spam** in real time using Natural Language Processing and a trained Naive Bayes model.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Screenshots](#screenshots)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Run the App](#run-the-app)
- [How It Works](#how-it-works)
- [Dataset](#dataset)
- [Author](#author)
- [License](#license)

---

## Features

- **Real-Time Spam Detection** — Paste any email/SMS text and get an instant spam or ham prediction.
- **User Authentication** — Sign-up / Sign-in system with SQLite database.
- **Responsive UI** — Clean, modern interface built with Bootstrap and custom CSS.
- **Dark / Light Mode** — Toggle between themes on the classifier page.
- **NLP Pipeline** — Tokenization, stemming (Porter Stemmer), and TF-IDF vectorization.
- **Pre-trained ML Model** — Uses a pickled Multinomial Naive Bayes model for fast predictions.
- **Zero External DB Setup** — SQLite is used out of the box (no MySQL installation needed).

---

## Tech Stack

| Layer         | Technology                              |
| ------------- | --------------------------------------- |
| Backend       | Python 3, Flask                         |
| Frontend      | HTML5, CSS3, JavaScript, Bootstrap 4    |
| ML / NLP      | scikit-learn, NLTK, TF-IDF, Naive Bayes |
| Database      | SQLite (built-in, zero config)          |
| Serialization | Pickle (model & vectorizer)             |

---

## Screenshots

### Home Page
![Home Page](../screenshots/home-page.png)

### Spam Classifier
![Classifier](../screenshots/classifier.png)

---

## Project Structure

```
SpamShield-AI/
├── Spam-Email-Classification/
│   ├── app.py                 # Flask application (routes, ML inference)
│   ├── model.pkl              # Pre-trained Naive Bayes model
│   ├── vectorizer.pkl         # Fitted TF-IDF vectorizer
│   ├── spam.csv               # Training dataset (5,572 messages)
│   ├── Message.txt            # Sample spam & ham texts for testing
│   ├── static/
│   │   ├── images/            # UI assets (hero, about, slider images)
│   │   ├── bootstrap.css      # Bootstrap 4 stylesheet
│   │   ├── home.css           # Landing page styles
│   │   ├── index.css          # Classifier page styles
│   │   ├── signin.css         # Sign-in page styles
│   │   ├── signup.css         # Sign-up page styles
│   │   ├── responsive.css     # Media queries
│   │   ├── index.js           # Classifier page logic
│   │   ├── signin.js          # Sign-in form validation
│   │   └── signup.js          # Sign-up form validation
│   └── templates/
│       ├── home.html          # Landing page
│       ├── about.html         # About page
│       ├── index.html         # Classifier / dashboard
│       ├── result.html        # Prediction result
│       ├── signin.html        # Login page
│       └── signup.html        # Registration page
└── README.md
```

---

## Getting Started

### Prerequisites

- **Python 3.8+** installed ([Download](https://www.python.org/downloads/))
- `pip` package manager

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Kris-gadara/SpamShield-AI.git
   cd SpamShield-AI/Spam-Email-Classification
   ```

2. **Create a virtual environment (recommended)**

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install flask nltk scikit-learn
   ```

### Run the App

```bash
python app.py
```

Open your browser and navigate to: **http://127.0.0.1:5000/**

---

## How It Works

1. **Text Pre-processing** — The input text is lowercased, tokenized with NLTK, non-alphanumeric tokens are removed, and Porter Stemming is applied.
2. **TF-IDF Vectorization** — The cleaned text is transformed into a numerical feature vector using the pre-fitted TF-IDF vectorizer.
3. **Classification** — The feature vector is fed into the trained Multinomial Naive Bayes model which outputs either **Spam** (1) or **Not Spam** (0).
4. **Result Display** — The prediction is rendered on the result page.

---

## Dataset

The model is trained on the [SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset) containing **5,572** labeled messages (spam / ham) in English.

---

## Author

**Kriskumar Gadara**

- GitHub: [@Kris-gadara](https://github.com/Kris-gadara)

---

## License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute.

---

> **Disclaimer:** This project is built for educational and demonstration purposes. The ML model accuracy depends on the training data and may not be suitable for production-grade email filtering.
