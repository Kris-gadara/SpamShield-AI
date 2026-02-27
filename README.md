<div align="center">

# 🛡️ SpamShield AI

### Intelligent Email & SMS Spam Classifier

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org)
[![NLTK](https://img.shields.io/badge/NLTK-NLP-154f3c?style=for-the-badge)](https://www.nltk.org)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<br/>

> _A machine-learning-powered web application that classifies email and SMS messages as **Spam** or **Not Spam** in real time — using Natural Language Processing, TF-IDF vectorization, and a trained Naive Bayes model._

<br/>

---

</div>

## 📸 Screenshots

<div align="center">

### 🏠 Home Page

<img src="screenshots/home-page.png" alt="SpamShield AI - Home Page" width="90%" style="border-radius: 12px; box-shadow: 0 4px 20px rgba(0,0,0,0.15);"/>

<br/><br/>

### 🔍 Spam Classifier

<img src="screenshots/classifier.png" alt="SpamShield AI - Classifier" width="90%" style="border-radius: 12px; box-shadow: 0 4px 20px rgba(0,0,0,0.15);"/>

</div>

---

## ✨ Features

| Feature                         | Description                                                        |
| ------------------------------- | ------------------------------------------------------------------ |
| 🔎 **Real-Time Spam Detection** | Paste any email or SMS text and get an instant spam/ham prediction |
| 🔐 **User Authentication**      | Complete sign-up & sign-in system with secure session management   |
| 🗄️ **Zero-Config Database**     | SQLite used out of the box — no external DB installation needed    |
| 🎨 **Responsive UI**            | Clean, modern interface built with Bootstrap 4 and custom CSS      |
| 🌗 **Dark / Light Mode**        | Toggle between themes on the classifier page                       |
| 🧠 **NLP Pipeline**             | Tokenization → Punctuation Removal → Porter Stemming → TF-IDF      |
| ⚡ **Pre-trained ML Model**     | Pickled Multinomial Naive Bayes model for instant predictions      |
| 📊 **5,572+ Training Samples**  | Trained on the SMS Spam Collection dataset from UCI/Kaggle         |

---

## 🛠️ Tech Stack

<div align="center">

|    Layer     |                                                                                                                                                                                                      Technology                                                                                                                                                                                                       |          Purpose           |
| :----------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------: |
| **Backend**  |                                                                                                                  ![Python](https://img.shields.io/badge/Python_3-3776AB?style=flat-square&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000?style=flat-square&logo=flask)                                                                                                                  |    Server, routing, API    |
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JS](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Bootstrap](https://img.shields.io/badge/Bootstrap_4-7952B3?style=flat-square&logo=bootstrap&logoColor=white) |     UI & interactivity     |
| **ML / NLP** |                                                                                                                 ![sklearn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![NLTK](https://img.shields.io/badge/NLTK-154f3c?style=flat-square)                                                                                                                  | Model training & inference |
| **Database** |                                                                                                                                                          ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)                                                                                                                                                          |     User data storage      |

</div>

---

## 🧪 How It Works

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Raw Email / │───▶│    Text      │───▶│   TF-IDF     │───▶│  Naive Bayes │
│  SMS Input   │    │ Pre-process  │    │ Vectorizer   │    │  Classifier  │
└──────────────┘    └──────────────┘    └──────────────┘    └──────┬───────┘
                     ▪ Lowercase                                   │
                     ▪ Tokenize (NLTK)                             ▼
                     ▪ Remove punctuation              ┌──────────────────┐
                     ▪ Porter Stemming                 │  ✅ Not Spam     │
                                                       │  OR              │
                                                       │  🚫 Spam         │
                                                       └──────────────────┘
```

**Step-by-step:**

1. **Text Pre-processing** — Input is lowercased, tokenized with NLTK, non-alphanumeric tokens are removed, and Porter Stemming is applied.
2. **TF-IDF Vectorization** — The cleaned text is transformed into a numerical feature vector using the pre-fitted TF-IDF vectorizer.
3. **Classification** — The feature vector is fed into the trained Multinomial Naive Bayes model which outputs **Spam** (1) or **Not Spam** (0).
4. **Result Display** — The prediction is instantly rendered on the result page.

---

## 📂 Project Structure

```
SpamShield-AI/
│
├── 📄 README.md                       # You are here
├── 📄 .gitignore
├── 📁 screenshots/
│   ├── 🖼️ home-page.png               # Landing page screenshot
│   └── 🖼️ classifier.png              # Classifier page screenshot
│
└── 📁 Spam-Email-Classification/
    ├── 🐍 app.py                       # Flask app (routes, ML inference, auth)
    ├── 🤖 model.pkl                    # Pre-trained Naive Bayes model
    ├── 📐 vectorizer.pkl               # Fitted TF-IDF vectorizer
    ├── 📊 spam.csv                     # Training dataset (5,572 messages)
    ├── 📝 Message.txt                  # Sample spam & ham texts for testing
    │
    ├── 📁 static/
    │   ├── 📁 images/                  # UI assets (hero, about, slider)
    │   ├── 🎨 bootstrap.css            # Bootstrap 4 stylesheet
    │   ├── 🎨 home.css                 # Landing page styles
    │   ├── 🎨 index.css                # Classifier page styles
    │   ├── 🎨 signin.css / signup.css  # Auth page styles
    │   ├── 🎨 responsive.css           # Responsive media queries
    │   └── ⚙️ index.js / signin.js / signup.js
    │
    └── 📁 templates/
        ├── 🌐 home.html                # Landing page
        ├── 🌐 about.html               # About page
        ├── 🌐 index.html               # Classifier dashboard
        ├── 🌐 result.html              # Prediction result
        ├── 🌐 signin.html              # Login page
        └── 🌐 signup.html              # Registration page
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.8+** — [Download here](https://www.python.org/downloads/)
- **pip** — comes bundled with Python

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Kris-gadara/SpamShield-AI.git
cd SpamShield-AI/Spam-Email-Classification

# 2. (Optional) Create a virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# 3. Install dependencies
pip install flask nltk scikit-learn
```

### Run the App

```bash
python app.py
```

Then open **http://127.0.0.1:5000/** in your browser. 🎉

---

## 📊 Dataset

The model is trained on the **[SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)** from UCI / Kaggle:

| Metric           | Value         |
| ---------------- | ------------- |
| Total Messages   | 5,572         |
| Ham (Legitimate) | 4,825 (86.6%) |
| Spam             | 747 (13.4%)   |
| Language         | English       |

---

## 🗺️ Application Routes

| Route       | Method | Description                      |
| ----------- | ------ | -------------------------------- |
| `/`         | GET    | Home / Landing page              |
| `/about`    | GET    | About page                       |
| `/signin`   | GET    | Login page                       |
| `/signup`   | GET    | Registration page                |
| `/register` | POST   | Process user registration        |
| `/login`    | POST   | Authenticate user                |
| `/index`    | GET    | Spam classifier (requires login) |
| `/predict`  | POST   | Classify input text              |
| `/logout`   | GET    | End user session                 |

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. **Fork** this repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

---

## 👤 Author

<div align="center">

**Kriskumar Gadara**

[![GitHub](https://img.shields.io/badge/GitHub-Kris--gadara-181717?style=for-the-badge&logo=github)](https://github.com/Kris-gadara)

</div>

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute.

---

<div align="center">

_⭐ If you found this project useful, consider giving it a star!_

<br/>

> **Disclaimer:** This project is built for educational and demonstration purposes. The ML model accuracy depends on the training data and may not be suitable for production-grade email filtering.

</div>
