# Phishing URL Detection using Machine Learning

An intelligent system to detect phishing URLs in real-time using Machine Learning algorithms.

---

## 📌 Overview

Phishing attacks are one of the most common cyber threats where malicious websites impersonate legitimate ones to deceive users and steal sensitive information. Traditional detection methods like blacklisting are often ineffective against newly created phishing domains. This project leverages Machine Learning algorithms to detect phishing URLs based on extracted lexical, structural, and domain-based features. The system includes a real-time web interface where users can enter a URL and receive an immediate classification result with a confidence score.

---

## 🎯 Problem Statement

Phishing attacks persistently compromise user security by manipulating individuals into submitting confidential information to fraudulent websites. The core challenge lies in the inability of traditional security systems—reliant on fixed rule sets or URL blacklists—to effectively identify newly generated or subtly altered phishing URLs. This reactive limitation necessitates a more intelligent and adaptive solution that can dynamically detect phishing threats based on the inherent characteristics of the URLs themselves.

---

## 📊 Dataset

| Aspect | Description |
|--------|-------------|
| **Source** | Kaggle |
| **Samples** | 10,000 URLs (5,000 Phishing + 5,000 Legitimate) |
| **Features** | 48 diverse attributes covering lexical, structural, and content-based cues |
| **Collection Period** | January to May 2015 |
| **Class Balance** | Balanced (1:1 ratio) - Ensures unbiased model training |
| **Research Validation** | Frequently cited in phishing detection studies |

---

## 📋 Key Features Extracted

|       Feature Category          |                             Description                                        |
|---------------------------------|--------------------------------------------------------------------------------|
| **Lexical Attributes**          | URL length, presence of special characters (@, -, /), suspicious keyword usage |
| **Content-Based Signals**       | Detection of embedded login forms, hidden iframes, obfuscated JavaScript       |
| **Structural Indicators**       | Number of subdomains, IP address usage, suspicious directory depths            |
| **Security Features**           | SSL certificate presence, validity, domain registration age                    |

---

## 🏗️ Project Architecture
Phishing URL Detection/ <br>
│
├── dataset/ <br>
│       └── dataset_phishing.csv<br>
│
├── static/<br>
│       └── style.css<br>
│
├── templates/<br>
│       ├── index.html # Home/Landing Page <br>
│       ├── login.html # User Login<br>
│       ├── register.html # User Registration<br>
│       ├── dashboard.html # URL Evaluation Interface<br>
│       └── result.html # Classification Result<br>
│
├── app.py # Flask Application<br>
|   requirements.txt # Dependencies<br>

---

## 🔧 Tech Stack

### Languages & Framework
- **Python** – Core programming language
- **Flask** – Web framework for deployment

### Libraries
|       Library     |               Purpose              |
|-------------------|------------------------------------|
| pandas            | Data loading and preprocessing     |
| numpy             | Numerical operations               |
| scikit-learn      | ML model training and evaluation   |
| matplotlib        | Data visualization                 |
| joblib/pickle     | Model persistence                  |

### System Requirements
|     Component     |       Specification      |
|-------------------|--------------------------|
| **Processor**     | Intel Core i5 or above   |
| **RAM**           | Minimum 4 GB             |
| **Disk**          | At least 1 GB free space |
| **OS**            | Windows, Linux, or macOS |
| **Browser**       | Chrome or Firefox        |

---

## 🤖 Machine Learning Models

The following algorithms were trained and evaluated:

1. **Logistic Regression**
2. **Decision Tree**
3. **Random Forest**
4. **Support Vector Machine (SVM)**

Each model underwent hyperparameter tuning using cross-validation to optimize performance.

---

## 📈 Evaluation Metrics

- **Accuracy** – Overall correctness of predictions
- **Precision** – True positives among positive predictions
- **Recall** – True positives among actual positives
- **F1-Score** – Harmonic mean of precision and recall
- **Confusion Matrix** – Visual representation of predictions

---

## 🚀 Workflow

Step 1: Dataset Collection & Preprocessing
↓
Step 2: Feature Extraction (48 features)
↓
Step 3: Model Training (4 ML algorithms)
↓
Step 4: Performance Comparison & Evaluation
↓
Step 5: Deployment (Flask Web Interface)

---

## 💻 Web Interface

The application provides a user-friendly interface with:

|           Page            |                 Description                  |
|---------------------------|----------------------------------------------|
| **Home Page**             | Landing page with login/register options     |
| **Registration Page**     | Secure user signup                           |
| **Login Page**            | Authenticated access                         |
| **Dashboard**             | URL input for analysis                       |
| **Result Page**           | Instant classification with confidence score |

---

## 🔍 Visualizations & Insights

1. **Class Distribution** – Balanced legitimate vs phishing URLs ensuring fair evaluation
2. **Feature Comparison** – Phishing URLs show higher variance in length and digit ratio
3. **Symbol Frequency** – Phishing URLs contain more suspicious symbols (@, %, $)
4. **Redirection Behavior** – Brand impersonation and character repetition patterns
5. **Domain Age Analysis** – Legitimate domains are significantly older than phishing domains

---

## ✅ Results Achieved

- ✅ Successfully demonstrated ML can detect phishing URLs with high accuracy
- ✅ Identified optimal algorithm through cross-validation and hyperparameter tuning
- ✅ Developed fully functional Flask application for real-time URL classification
- ✅ Deployed production-ready system using joblib/pickle
- ✅ Validated key phishing indicators: URL length, suspicious symbols, domain age
- ✅ Created user-friendly solution making cybersecurity accessible

---

## 🔮 Future Scope

- **Browser Extension** – Lightweight in-browser URL analysis with instant alerts
- **Deep Learning Models** – LSTM, CNN for potentially higher accuracy
- **Real-time Scraping Module** – Automated feature extraction from new links
- **API Integration** – WHOIS and Google Safe Browsing APIs for enriched validation

---

## 📂 Installation & Setup

### 1. Clone the Repository:
git clone https://github.com/yourusername/phishing-url-detection.git
cd phishing-url-detection

### 2. Create Virtual Environment:
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

### 3. Install Dependencies:
pip install -r requirements.txt

### 4. Run the Application:
python app.py

### 5. Access the Web Interface
Open your browser and navigate to: http://127.0.0.1:5000

---

## 📁 requirements.txt:

pandas <br>
numpy <br>
scikit-learn <br>
flask <br>
matplotlib <br>
joblib <br>

---

## 🤝 Contributors:

Group 3 - CSIT

---

## 🙏 Acknowledgments:

Mentors and team for their guidance and support
Kaggle for providing the dataset
Open-source community for libraries and tools

---

## 📧 Contact:

For any queries or suggestions, feel free to reach out!

---

## #MachineLearning #Cybersecurity #PhishingDetection #Python #Flask #AI #DataScience