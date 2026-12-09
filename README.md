<div align="center">

# 📈 ChurnPulse

### Intelligent Customer Churn Prediction System

**Predict. Analyze. Retain.**

An end-to-end Machine Learning platform designed to identify
customers at risk of leaving and enable proactive customer
retention through real-time predictive analytics.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Explore_ChurnPulse-0891B2?style=for-the-badge&logo=render&logoColor=white)](https://churnpulse-frontend.onrender.com/)
[![GitHub](https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github)](https://github.com/bipulsinghaniya/ChurnAI)

<br>

<img src="https://skillicons.dev/icons?i=python,sklearn,flask,react,vite,tailwind,js" />

<br>

![Dataset](https://img.shields.io/badge/Dataset-7%2C043_Customers-0891B2?style=flat-square)
![Model](https://img.shields.io/badge/Model-Random_Forest-16A34A?style=flat-square)
![Recall](https://img.shields.io/badge/Churn_Recall-79%25-0D9488?style=flat-square)
![F1 Score](https://img.shields.io/badge/F1_Score-0.64-2563EB?style=flat-square)
![Accuracy](https://img.shields.io/badge/Accuracy-76.30%25-7C3AED?style=flat-square)

</div>

---

## 📖 Overview

**ChurnPulse** is an end-to-end Machine Learning application
that predicts customer churn in the telecommunications industry.

The platform analyzes customer demographics, subscription details,
service usage, contract types, and billing information to identify
customers who are likely to discontinue their services.

Powered by a hyperparameter-tuned Random Forest classifier,
ChurnPulse combines predictive modeling, REST API-based inference,
and an interactive React dashboard within a single application.

### Project Objectives

- Identify customers with a high probability of churn.
- Support proactive customer retention strategies.
- Compare classification models using relevant evaluation metrics.
- Prioritize churn detection through recall optimization.
- Deploy a trained Machine Learning model as a web application.

## 📊 Model Performance at a Glance

<div align="center">

| Customer Records | Accuracy | Churn Recall | Churn F1-Score |
| :---: | :---: | :---: | :---: |
| **7,043** | **76.30%** | **79%** | **0.64** |

</div>

**Selected Model:** Hyperparameter-Tuned Random Forest Classifier

**Optimization Objective:** Improve churn recall while maintaining
a reasonable balance between precision and overall performance.

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🧠 Machine Learning Pipeline | Data exploration, preprocessing, training, and evaluation |
| 📊 Real-Time Prediction | Predict customer churn through an interactive dashboard |
| 🎯 Probability Scoring | Estimate the probability of customer churn |
| 🚦 Risk Assessment | Categorize customers into Low, Medium, and High risk levels |
| 🔍 Customer Analysis | Analyze customer contracts, services, and billing profiles |
| ⚖️ Model Optimization | Hyperparameter tuning and balanced class weights |
| 🛡️ Data Leakage Prevention | Fit preprocessing transformations only on training data |
| 📈 Model Comparison | Benchmark Logistic Regression and Random Forest models |
| ⚡ REST API | Flask-based model inference and JSON responses |
| 🎨 Interactive Dashboard | Modern React interface with teal-blue gradient accents |

## 📁 Dataset

The project uses the **Telco Customer Churn Dataset**, containing
customer demographics, subscription details, service information,
and billing attributes.

| Dataset Property | Description |
| :--- | :--- |
| Dataset | Telco Customer Churn |
| Total Records | 7,043 |
| Domain | Telecommunications |
| Problem Type | Binary Classification |
| Target Variable | Churn |
| Target Classes | Yes / No |
| Dataset Source | Kaggle |

### Feature Categories

| Category | Features |
| :--- | :--- |
| Demographics | Gender, SeniorCitizen, Partner, Dependents |
| Account Information | Tenure, Contract, PaperlessBilling |
| Phone Services | PhoneService, MultipleLines |
| Internet Services | InternetService, OnlineSecurity, OnlineBackup |
| Additional Services | DeviceProtection, TechSupport, StreamingTV, StreamingMovies |
| Billing Information | PaymentMethod, MonthlyCharges, TotalCharges |

## 🧠 Machine Learning Pipeline

The Machine Learning workflow covers the complete lifecycle
from raw customer data to deployed model inference.

```mermaid
flowchart TD

    A[Telco Customer Churn Dataset] --> B[Exploratory Data Analysis]
    B --> C[Data Cleaning]
    C --> D[Train-Test Split]

    D --> E[Feature Preprocessing]

    E --> F[OneHotEncoder]
    E --> G[StandardScaler]

    F --> H[Model Training]
    G --> H

    H --> I[Logistic Regression]
    H --> J[Random Forest]

    I --> K[Hyperparameter Tuning]
    J --> K

    K --> L[Model Evaluation]
    L --> M[Model Selection]

    M --> N[Tuned Random Forest]
    N --> O[Model Serialization]
    O --> P[Flask API Deployment]

    style A fill:#0e7490,color:#fff
    style E fill:#4338ca,color:#fff
    style N fill:#15803d,color:#fff
    style P fill:#0f766e,color:#fff
```

### 01 — Exploratory Data Analysis

- Understand customer demographics and account attributes.
- Analyze churn distribution and class imbalance.
- Explore relationships between customer features and churn.
- Examine contract types, service usage, and billing patterns.

### 02 — Data Preprocessing

- Clean and prepare customer records.
- Separate numerical and categorical features.
- Apply OneHotEncoder to categorical variables.
- Apply StandardScaler to numerical variables.
- Fit preprocessing transformations only on training data.
- Reuse fitted transformations during model inference.

### 03 — Model Training

The following classification approaches were evaluated:

- Logistic Regression
- Hyperparameter-Tuned Logistic Regression
- Hyperparameter-Tuned Random Forest

### 04 — Model Optimization

- Hyperparameter tuning to improve classification performance.
- Balanced class weights to address class imbalance.
- Recall-focused model comparison.
- Selection based on churn detection performance.

### 05 — Model Serialization

The selected model and fitted preprocessing objects are saved
for reuse during API inference.

| Saved Artifact | Responsibility |
| :--- | :--- |
| `customer_churn_model.pkl` | Trained Random Forest classifier |
| `encoder.pkl` | Fitted categorical feature encoder |
| `scaler.pkl` | Fitted numerical feature scaler |

## 📈 Model Evaluation & Comparison

Multiple classification models were benchmarked using accuracy,
precision, recall, and F1-score.

| Model | Accuracy | Churn Precision | Churn Recall | Churn F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression | **80.70%** | **66%** | 56% | 0.61 |
| Tuned Logistic Regression | 74.24% | 51% | 78% | 0.62 |
| **Tuned Random Forest** | 76.30% | 54% | **79%** | **0.64** |

### Why Random Forest?

Although standard Logistic Regression achieved higher accuracy,
the tuned Random Forest achieved the highest churn recall and
F1-score among the evaluated models.

In customer churn prediction, failing to identify a customer
who is about to leave can be more costly than contacting a
customer who intends to stay.

Therefore, recall was prioritized during model selection.

| Evaluation Metric | Importance |
| :--- | :--- |
| Accuracy | Overall proportion of correct predictions |
| Precision | Reliability of predicted churn cases |
| Recall | Ability to identify actual churn customers |
| F1-Score | Balance between precision and recall |

### Business-Oriented Model Selection

```mermaid
flowchart LR

    A[Model Evaluation] --> B{Business Objective}

    B --> C[Maximize Accuracy]
    B --> D[Improve Churn Detection]

    C --> E[Logistic Regression]
    D --> F[Tuned Random Forest]

    F --> G[79% Churn Recall]
    G --> H[Selected Model]

    style F fill:#0f766e,color:#fff
    style G fill:#0e7490,color:#fff
    style H fill:#15803d,color:#fff
```

The selected model represents a trade-off between detecting
more at-risk customers and generating additional false positives.

## 🏗️ System Architecture

ChurnPulse follows a modular architecture that separates the
frontend application, backend API, preprocessing artifacts,
and trained Machine Learning model.

```mermaid
flowchart TD

    U[User] --> F[React Dashboard]

    F -->|HTTP POST /predict| B[Flask REST API]

    B --> V[Input Validation]
    V --> P[Feature Transformation]

    P --> C[Categorical Features]
    P --> N[Numerical Features]

    C --> E[OneHotEncoder]
    N --> S[StandardScaler]

    E --> M[Random Forest Classifier]
    S --> M

    M --> R[Churn Prediction]
    M --> PR[Churn Probability]

    R --> J[JSON Response]
    PR --> J

    J --> F
    F --> D[Risk Assessment Dashboard]

    style F fill:#0e7490,color:#fff
    style B fill:#4338ca,color:#fff
    style M fill:#15803d,color:#fff
    style D fill:#0f766e,color:#fff
```

## 🔄 Application Workflow

1. User enters customer demographic and subscription details.
2. React sends customer information to the Flask REST API.
3. Backend validates and prepares the input features.
4. Saved preprocessing objects transform the input data.
5. Random Forest generates a prediction and probability score.
6. Flask returns the prediction as a JSON response.
7. The dashboard displays the churn prediction and risk assessment.

## 🛠️ Technology Stack

### Machine Learning & Data Science

<img src="https://skillicons.dev/icons?i=python,sklearn" />

| Technology | Purpose |
| :--- | :--- |
| Python | Machine Learning and data processing |
| Scikit-learn | Model training, preprocessing, and evaluation |
| Pandas | Data manipulation and exploratory analysis |
| NumPy | Numerical computation |
| Joblib | Model and preprocessing serialization |
| Jupyter Notebook | Experimentation and model development |

### Backend

<img src="https://skillicons.dev/icons?i=python,flask" />

| Technology | Purpose |
| :--- | :--- |
| Flask | REST API development |
| Flask-CORS | Cross-origin API communication |
| Joblib | Loading trained model artifacts |
| JSON | Request and response data exchange |

### Frontend

<img src="https://skillicons.dev/icons?i=react,vite,tailwind,js,html,css" />

| Technology | Purpose |
| :--- | :--- |
| React 19 | Interactive user interface |
| Vite | Frontend development and build tooling |
| Tailwind CSS | Utility-first styling |
| JavaScript | Application logic |
| Lucide React | Interface icons and visual elements |

### Development & Deployment

<img src="https://skillicons.dev/icons?i=git,github,vscode" />

| Technology | Purpose |
| :--- | :--- |
| Git | Version control |
| GitHub | Source code management |
| Render | Application deployment |
| VS Code | Development environment |

## 📂 Project Structure

```text
ChurnAI/
│
├── backend/
│   ├── app.py
│   └── requirements.txt
│
├── data/
│   └── Telco-Customer-Churn.csv
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── models/
│   ├── customer_churn_model.pkl
│   ├── encoder.pkl
│   └── scaler.pkl
│
├── notebooks/
│   └── 01_data_exploration.ipynb
│
├── .gitignore
├── README.md
└── RUN.md
```

## ⚙️ Getting Started

### Prerequisites

Ensure the following are installed before running the project:

- Python 3.9 or above
- Node.js and npm compatible with the frontend dependencies
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/bipulsinghaniya/ChurnAI.git
cd ChurnAI
```

### 2. Backend Setup

Navigate to the backend directory.

```bash
cd backend
```

Create a Python virtual environment.

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

Install the required Python dependencies.

```bash
pip install -r requirements.txt
```

Start the Flask API server.

```bash
python app.py
```

The backend API runs at:

```text
http://127.0.0.1:5000
```

### 3. Frontend Setup

Open a new terminal from the project root.

```bash
cd frontend
npm install
npm run dev
```

Open the frontend application at:

```text
http://localhost:5173
```

For additional setup instructions and troubleshooting,
refer to [RUN.md](./RUN.md).

## 📡 API Documentation

### Predict Customer Churn

| Property | Value |
| :--- | :--- |
| Endpoint | `/predict` |
| HTTP Method | `POST` |
| Content-Type | `application/json` |
| Purpose | Generate customer churn prediction |

### Example Request

```json
{
  "gender": "Female",
  "SeniorCitizen": 0,
  "Partner": "Yes",
  "Dependents": "No",
  "tenure": 5,
  "PhoneService": "Yes",
  "MultipleLines": "No",
  "InternetService": "Fiber optic",
  "OnlineSecurity": "No",
  "OnlineBackup": "No",
  "DeviceProtection": "No",
  "TechSupport": "No",
  "StreamingTV": "No",
  "StreamingMovies": "No",
  "Contract": "Month-to-month",
  "PaperlessBilling": "Yes",
  "PaymentMethod": "Electronic check",
  "MonthlyCharges": 75.50,
  "TotalCharges": 377.50
}
```

### Example Response

```json
{
  "prediction": 1,
  "result": "Churn",
  "churn_probability": 78.42
}
```

### Response Interpretation

| Field | Description |
| :--- | :--- |
| `prediction` | Binary classification output |
| `result` | Human-readable prediction |
| `churn_probability` | Estimated churn probability in percentage |

A prediction value of `1` represents churn, while `0`
represents no churn.

The probability score supports customer risk assessment
within the frontend dashboard.

## 💡 Engineering Highlights

- **End-to-End ML Development** — From raw dataset analysis
  to deployed Machine Learning inference.

- **Data Leakage Prevention** — Preprocessing transformations
  are fitted only on training data.

- **Class Imbalance Handling** — Balanced class weights
  improve detection of minority-class churn cases.

- **Business-Oriented Evaluation** — Recall and F1-score
  are prioritized alongside accuracy.

- **Reusable Model Artifacts** — Trained model, encoder,
  and scaler are serialized for inference.

- **Training-Inference Consistency** — Saved preprocessing
  objects are reused during prediction.

- **REST API Integration** — Flask connects the trained
  Machine Learning model with the frontend application.

- **Modular Architecture** — Separation of model development,
  backend inference, and frontend presentation.

## 🏢 Business Applications

ChurnPulse demonstrates how predictive analytics can support
customer retention across subscription-based businesses.

| Industry | Potential Application |
| :--- | :--- |
| Telecommunications | Identify subscribers at risk of leaving |
| Banking | Support customer attrition analysis |
| SaaS Platforms | Identify potential subscription cancellations |
| Insurance | Analyze customer retention risks |
| Streaming Services | Predict subscription discontinuation |

The current model is trained on telecom customer data.
Applying it to other industries would require appropriate
domain-specific datasets, retraining, and validation.

## ⚠️ Model Limitations

- The model is trained on a telecom-specific dataset.
- Higher recall comes with a trade-off in precision.
- Prediction probabilities may require calibration.
- Performance may change with new customer behavior.
- Predictions should support, rather than replace,
  business decisions.

## 🚀 Deployment

ChurnPulse is deployed on Render and can be accessed online.

<div align="center">

[![Launch ChurnPulse](https://img.shields.io/badge/Launch_ChurnPulse-Live_Prediction_Dashboard-0891B2?style=for-the-badge&logo=render&logoColor=white)](https://churnpulse-frontend.onrender.com/)

</div>

> The initial request may take some time if the hosting
> service is inactive.

## 🗺️ Future Roadmap

- [ ] SHAP-based model explainability
- [ ] Feature importance visualization
- [ ] XGBoost and LightGBM model benchmarking
- [ ] Probability calibration and threshold optimization
- [ ] Batch customer churn prediction
- [ ] MLflow or Weights & Biases experiment tracking
- [ ] Model performance and data drift monitoring
- [ ] Automated model retraining pipeline
- [ ] Docker-based deployment
- [ ] Customer retention recommendations

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Commit and push your changes.
5. Open a pull request.

## 👨‍💻 Developer

<div align="center">

### Bipul Singhaniya

**AI/ML Enthusiast | Full Stack Developer**

Building intelligent systems through Machine Learning,
Artificial Intelligence, and modern software engineering.

[![Portfolio](https://img.shields.io/badge/Portfolio-0891B2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://bipulsinghaniya.in)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/bipul-singhaniya/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bipulsinghaniya)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:singhaniyabipul9@gmail.com)

</div>

---

<div align="center">

### ⭐ Support the Project

If you find ChurnPulse useful, consider giving the repository a star.

**Turning Customer Data into Intelligent Decisions.**

</div>
