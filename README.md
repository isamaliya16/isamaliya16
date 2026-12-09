<div align="center">

<img src="assets/banner.svg" alt="Ayush Isamaliya, Entry-Level Data Scientist" width="100%" />

<br/>

[![Email](https://img.shields.io/badge/Email-aisamaliya8%40gmail.com-1E3A8A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aisamaliya8@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ayush%20Isamaliya-1E3A8A?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayush-isamaliya-686533312/)
[![Location](https://img.shields.io/badge/Surat%2C%20Gujarat-India-1E3A8A?style=for-the-badge&logo=googlemaps&logoColor=white)](#snapshot)

**Open to entry-level Data Scientist roles.**

</div>

---

## Start here

Pick the row that matches what you are looking for.

| If you are a... | You probably want to see | Jump to |
|---|---|---|
| **HR recruiter** | Role fit, education, certifications, contact | [Snapshot](#snapshot) · [Education](#education) · [Certifications](#certifications) |
| **Hiring or professional manager** | Real work experience, delivered projects, measurable results | [Experience](#experience) · [Projects](#projects) |
| **Senior data analyst** | Data cleaning, SQL, EDA, Power BI and data-quality checking | [Skills and evidence](#skills-and-evidence) · [Amazon Delivery Analytics](#5-amazon-delivery-analytics) · [Experience](#experience) |
| **Senior data scientist** | Model selection, metrics, baselines, deployment choices | [Churn platform](#1-churn--retention-platform) · [ReviewRadar](#2-reviewradar) · [Smart Outcome Predictor](#3-smart-outcome-predictor) |

---

## Snapshot

| | |
|---|---|
| **Target role** | Entry-level Data Scientist |
| **Education** | Integrated M.Sc. in Information Technology, GTU University (2023 to 2028, pursuing), **CGPA 8.90** |
| **Experience** | Data Science Intern + QA, Feb to Aug 2026: reviewed **~1,100 student projects** |
| **Strongest result** | Churn platform: **83.8% ROC-AUC**, **100,000 customers scored in ~30 seconds** |
| **Core stack** | Python · SQL · Pandas · Scikit-learn · Power BI |
| **Currently learning** | LLMs, RAG and AI agents |

<div align="center">

![Python](https://img.shields.io/badge/Python-1E3A8A?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-1E3A8A?style=flat-square&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-1E3A8A?style=flat-square&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1E3A8A?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1E3A8A?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1E3A8A?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-1E3A8A?style=flat-square&logo=pytorch&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-1E3A8A?style=flat-square&logo=powerbi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-1E3A8A?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1E3A8A?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-1E3A8A?style=flat-square&logo=git&logoColor=white)

</div>

---

## About

I am a Data Science student who likes taking a problem all the way through: clean the data, pick a model by comparing it with real baselines, then make the result usable through an API or dashboard. During my internship I also spent six months finding mistakes in other people's data projects, which made me careful about my own.

---

## Experience

**Data Science Intern + QA** · Red and White Skill Education (AI/ML and Data Science training institute) · Feb 2026 to Aug 2026

| What I did | Scale / scope |
|---|---|
| Evaluated student projects end to end, from data preprocessing to supervised and unsupervised models | **~1,100 projects** |
| Found bugs and logic errors across Python, SQL and Excel work, wrote detailed feedback, and verified the corrected resubmissions | Python · SQL · Excel |
| Checked Power BI dashboards for data accuracy, correct calculations and clear insights | Power BI |
| Reviewed project structure and workflow design, including feature engineering steps | Pandas · Scikit-learn |

---

## Projects

| # | Project | Type | Headline result |
|:-:|---|---|---|
| 1 | [Churn & Retention Platform](#1-churn--retention-platform) | ML + REST API + dashboard | 83.8% ROC-AUC · 100,000 customers in ~30 s |
| 2 | [ReviewRadar](#2-reviewradar) | NLP classifier + web app | 0.95 ROC-AUC on 22,641 reviews |
| 3 | [Smart Outcome Predictor](#3-smart-outcome-predictor) | Ensemble learning | 8 ensemble techniques compared |
| 4 | [Deep Learning & Transformers](#4-deep-learning--transformers) | ANN · CNN · RNN · Hugging Face | CNN 97.3% on MNIST |
| 5 | [Amazon Delivery Analytics](#5-amazon-delivery-analytics) | Data preprocessing | 50,000+ records cleaned |

### 1. Churn & Retention Platform

| | |
|---|---|
| **Problem** | Find which customers are likely to leave, and give a retention team something they can act on. |
| **Approach** | Compared calibrated Logistic Regression against Random Forest and XGBoost, and selected Logistic Regression. Served predictions through a Flask REST API and a dashboard with risk tiers and a campaign ROI planner. |
| **Engineering** | JWT authentication, role-based access control, Docker container, PyTest test suite. |
| **Result** | **77.5% recall · 83.8% ROC-AUC · 100,000 customers scored in ~30 seconds** |
| **Stack** | Python · Flask · SQLAlchemy · Scikit-learn · XGBoost · PostgreSQL · Redis · Docker · PyTest |
| **Code** | [github.com/isamaliya16/customer-churn-retention-platform](https://github.com/isamaliya16/customer-churn-retention-platform) |

### 2. ReviewRadar

| | |
|---|---|
| **Problem** | Predict whether a fashion review recommends the product. |
| **Data** | 22,641 fashion reviews |
| **Approach** | RegEx text cleaning, TF-IDF with n-grams, Word2Vec, Logistic Regression. Compared against a rule-based baseline and VADER. |
| **Result** | **0.88 recall · 0.95 ROC-AUC**, ahead of both baselines. |
| **App** | Streamlit app with an adjustable decision threshold and complaint-phrase extraction using POS tagging. |
| **Stack** | Python · NLTK · Gensim · Scikit-learn · Streamlit |
| **Code** | [github.com/isamaliya16/reviewradar-nlp](https://github.com/isamaliya16/reviewradar-nlp) |

### 3. Smart Outcome Predictor

| | |
|---|---|
| **Problem** | For an EdTech use case, predict course completion (classification) and final score (regression). |
| **Approach** | Compared eight ensemble techniques, including Bagging, AdaBoost, Gradient Boosting, LightGBM, XGBoost, Voting and Stacking. |
| **Result** | **Stacking performed best on both tasks.** Gradient Boosting was identified as the simpler alternative. |
| **Stack** | Python · Scikit-learn · XGBoost · LightGBM · Pandas |
| **Code** | [github.com/isamaliya16/Smart-Outcome-Predictor-using-Ensemble-Learning](https://github.com/isamaliya16/Smart-Outcome-Predictor-using-Ensemble-Learning) |

### 4. Deep Learning & Transformers

| Mini-project | Result | Compared with |
|---|---|---|
| Wine classification (ANN) | **94.4% accuracy** | n/a |
| MNIST digit classification (CNN) | **97.3% accuracy** | 95.5% ANN baseline |
| Temperature forecasting (GRU) | **RMSE 2.31** | 2.49 naive baseline |
| Image processing | OpenCV pipeline | n/a |
| Pre-trained transformers (DistilBERT, DistilGPT-2) | Question answering **9/10 correct**, plus fill-mask and text generation | n/a |

**Stack:** Python · TensorFlow · Keras · PyTorch · OpenCV · Hugging Face Transformers
**Code:** [github.com/isamaliya16/DL--ANN-CNN-RNN-Transformers](https://github.com/isamaliya16/DL--ANN-CNN-RNN-Transformers)

### 5. Amazon Delivery Analytics

| | |
|---|---|
| **Problem** | Prepare raw last-mile delivery data so it is ready for delivery-time and delay models. |
| **Data** | 50,000+ Amazon India delivery records |
| **Approach** | Data cleaning, EDA, missing-value imputation, outlier handling, feature engineering, encoding and scaling. |
| **Stack** | Python · Pandas · NumPy · Matplotlib |
| **Code** | [github.com/isamaliya16/Amazon-delivery-analytics-preprocessing](https://github.com/isamaliya16/Amazon-delivery-analytics-preprocessing) |

---

## Skills and evidence

Each skill area points to where you can see it in use.

| Area | Tools | Where to see it |
|---|---|---|
| **Data cleaning and EDA** | Pandas · NumPy · SciPy · Matplotlib · Seaborn | [Amazon Delivery Analytics](#5-amazon-delivery-analytics) · internship project reviews |
| **SQL and databases** | SQL · MySQL · SQL Server · PostgreSQL · SQLAlchemy | HackerRank SQL (Advanced) · [Churn platform](#1-churn--retention-platform) · SQL work reviewed at internship |
| **BI and reporting** | Power BI · Excel | Dashboard reviews at internship · Microsoft data analysis certificate |
| **Machine learning** | Scikit-learn · XGBoost · LightGBM · SMOTE · hyperparameter tuning | [Churn platform](#1-churn--retention-platform) · [Smart Outcome Predictor](#3-smart-outcome-predictor) |
| **Deep learning and NLP** | TensorFlow · Keras · PyTorch · NLTK · Gensim · Hugging Face · OpenCV | [ReviewRadar](#2-reviewradar) · [Deep Learning & Transformers](#4-deep-learning--transformers) |
| **Deployment and engineering** | Flask · FastAPI · Streamlit · Docker · Redis · Git · PyTest · JWT | [Churn platform](#1-churn--retention-platform) · [ReviewRadar](#2-reviewradar) |
| **Generative AI** | LLMs · Prompt engineering | Microsoft + LinkedIn and LinkedIn Learning certificates |
| **Foundations** | Python · C · C++ · OOP · Data Structures | University coursework |

---

## Education

| Institution | Program | Years | Score |
|---|---|---|---|
| **GTU University** | Integrated M.Sc. in Information Technology (pursuing) | 2023 to 2028 (expected) | CGPA **8.90** |
| **Red & White Skill Education** | AI / ML and Data Science Program | 2025 to 2026 | **85.00%** |
| **Mauni International School, Surat** | Higher Secondary, GSEB | 2021 to 2023 | **87.71%** |

---

## Certifications

| Certificate | Issuer | Focus |
|---|---|---|
| Data Fundamentals | IBM | Data basics |
| Career Essentials in Data Analysis | Microsoft + LinkedIn | Analysis workflow |
| Career Essentials in Generative AI | Microsoft + LinkedIn | Generative AI |
| Advanced Prompt Engineering Techniques | LinkedIn Learning | Prompting LLMs |
| SQL (Advanced) | HackerRank | SQL problem solving |

---

## Currently learning

LLM applications, retrieval-augmented generation (RAG) and AI agents.

---

<div align="center">

### Contact

[![Email](https://img.shields.io/badge/Email-aisamaliya8%40gmail.com-1E3A8A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aisamaliya8@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ayush%20Isamaliya-1E3A8A?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayush-isamaliya-686533312/)

</div>
