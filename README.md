# 🚀 Olist Intelligent Guardrail (E-commerce Logistics Intelligence)
> Turning logistics data into real-time risk intelligence for smarter delivery decisions.

<p align="center">
  <b>AI-Powered Delivery Risk Prediction</b><br>
  End-to-End Machine Learning &amp; Streaming Application<br><br>
  FastAPI · Streamlit · Scikit-learn · Plotly · Apache Kafka · PostgreSQL · Hugging Face Spaces
</p>

---

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-3.9.0%20KRaft-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face%20Spaces-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

---

## 🌍 Live Demo

👉 **[Launch App](https://huggingface.co/spaces/bringerofdarkness/olist-intelligent-guardrail)**  
*(Interactive AI dashboard with instant risk prediction)*

---

## 📸 App Preview

<p align="center">
  <img src="assets/prediction.png" width="48%">
  <img src="assets/static_analysis.png" width="48%">
</p>

<p align="center">
  <img src="assets/sidebar.png" width="260">
</p>

---

## 📌 Project Overview

**Olist Intelligent Guardrail** is an end-to-end machine learning system built to predict **delivery delay risk** in e-commerce logistics — before a shipment fails.

The platform supports two complementary paths:
1. **On-demand / batch inference:** FastAPI serves predictions to a Streamlit + Plotly dashboard for logistics managers.
2. **Real-time streaming inference:** A Kafka (KRaft) pipeline consumes incoming order events, runs the trained model, and writes idempotent risk scores into PostgreSQL for early intervention.

---

## 🧠 Problem Statement

Late deliveries harm customer satisfaction, seller reliability, marketplace trust, and operational efficiency. In typical e-commerce workflows, delays are discovered only *after* the promised date has passed.

The raw Olist data also adds engineering friction:
- Orders, items, payments, sellers, and reviews live in separate tables with different granularities.
- Delay risk depends on mixed signals: distance/logistics complexity, product weight, order value/freight ratio, seller history, and regional delay patterns.
- Offline batch scoring alone cannot flag new high-risk orders as they arrive.

This system predicts whether an order is **likely to be delayed**, enabling proactive intervention, smarter planning, and risk-aware routing.

---

## 🎯 Real-World Use Case

A logistics manager can:
1. Enter order details (distance, weight, price, seller risk, region) or send an event into the stream.
2. Instantly receive a **delay probability (0–100%)** and **Low / High risk** classification.
3. Take action:
   - Low risk → proceed normally
   - High risk → prioritize, reroute, or contact the customer

Raw data becomes an **actionable business decision in seconds**.

---

## ⚙️ System Architecture

~~~text
                              ┌──────────────────────────────┐
                              │  Streamlit + Plotly UI       │
                              │  (manual order input / view) │
                              └──────────────┬───────────────┘
                                             │ HTTP
                                             ▼
                              ┌──────────────────────────────┐
                              │  FastAPI Inference Layer     │
                              │  loads trained ML model      │
                              └──────────────┬───────────────┘
                                             │
                    ┌────────────────────────┴────────────────────────┐
                    ▼                                                 ▼
        ┌───────────────────────────┐                   ┌───────────────────────────────┐
        │ On-demand Prediction      │                   │ Real-Time Streaming Path      │
        │ (single / small batch)    │                   │ Kafka KRaft (olist.order.*)   │
        └───────────────────────────┘                   │ 3 partitions, keyed by order_id│
                                                         └──────────────┬────────────────┘
                                                                        ▼
                                                         ┌───────────────────────────────┐
                                                         │ Risk Consumer + ML Model      │
                                                         │ predict → idempotent upsert   │
                                                         │ commit Kafka offset AFTER DB  │
                                                         └──────────────┬────────────────┘
                                                                        ▼
                                                         ┌───────────────────────────────┐
                                                         │ PostgreSQL: risk_scores       │
                                                         │ (PK/unique: order_id)         │
                                                         └───────────────────────────────┘
~~~

---

## 🔑 Key Features

### ✅ Real-Time Prediction (API + Dashboard)
- Instant delay risk scoring with Low / High risk classification
- Confidence-based output
- Interactive Streamlit + Plotly UI for operations teams

### 📊 Executive Analytics Dashboard
- Delivery performance indicators
- Risk factor visualization
- Regional risk correlation insights

### 🧠 ML Intelligence
- Engineered features including:
  - logistics stress
  - freight ratio
  - seller reliability
  - regional late-delivery patterns
  - distance & product weight
- Ensemble model optimized for delay-risk classification

### ⚡ Real-Time Streaming Path (Kafka KRaft)
- Producer publishes order events to `olist-order-events` (3 partitions, keyed by `order_id`)
- Consumer loads the existing trained model and writes `delay_probability` + `risk_level` to PostgreSQL `risk_scores`
- **Idempotent writes** via `ON CONFLICT (order_id) DO NOTHING`
- **Manual Kafka offset commit only after PostgreSQL commit** (no data loss, no duplicates)
- Verified with a 100-event replay test (0 duplicates)

---

## 📁 Project Structure

~~~text
olist-intelligent-guardrail/
│
├── api/                      # FastAPI backend
├── frontend/                 # Streamlit UI
├── models/                   # Trained ML artifacts
├── data/                     # Dataset files
├── notebooks/                # EDA & feature engineering
├── src/                      # Core project modules
├── tests/                    # Testing scripts
│
├── kafka/                    # Phase: real-time streaming path
│   ├── producer.py           # Publishes order events (key=order_id, --limit flag)
│   └── risk_consumer.py      # Consumes events, runs ML model, writes risk_scores
│
├── sql/
│   └── 01_create_risk_scores.sql   # risk_scores table DDL (unique order_id)
│
├── docker-compose.kafka.yml  # Single-node Kafka KRaft + kafka-client
├── Dockerfile
└── README.md
~~~

---

## 🛠️ Tech Stack

| Layer | Technology | Role |
|---|---|---|
| ML Model | Scikit-learn | Delay-risk classification on engineered logistics features |
| Backend API | FastAPI | On-demand and batch prediction serving |
| Frontend | Streamlit | Interactive risk scoring & analytics dashboard |
| Visualization | Plotly | Risk factor and regional insights |
| Streaming | Apache Kafka (KRaft) | Real-time order event ingestion (topic `olist-order-events`) |
| Streaming DB Store | PostgreSQL (`risk_scores`) | Idempotent, queryable store of real-time risk scores |
| Containerization | Docker Compose | Reproducible local Kafka + client stack |
| Deployment | Hugging Face Spaces | Public live demo of the prediction UI |

---

## 📊 Model Intelligence

The model predicts the **probability of delivery delay** based on:
- 📍 Distance & logistics complexity
- 📦 Product weight & shipping load
- 💰 Order value & freight ratio
- 🏪 Seller reliability (historical performance)
- 🌍 Regional delay patterns

**Output:**
- 🎯 Delay Probability (0–100%)
- 🚦 Risk Classification (Low / High)

---

## 📂 Dataset

This project uses the **Brazilian E-Commerce Public Dataset by Olist**.

👉 Dataset Link: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce/code

The dataset provides transactional and logistics information supporting delivery behavior analysis, seller performance analysis, customer order flow understanding, and feature engineering for delay prediction.

---

## 🔗 Repository

👉 GitHub Repository: https://github.com/bringerofdarkness/olist-intelligent-guardrail

---

## 🚀 How to Run Locally

### 1. Clone Repository
~~~bash
git clone https://github.com/bringerofdarkness/olist-intelligent-guardrail.git
cd olist-intelligent-guardrail
~~~

### 2. Create & Activate Virtual Environment
~~~bash
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Mac/Linux
~~~

### 3. Install Dependencies
~~~bash
pip install -r api/requirements.txt
~~~

### 4. Run Backend
~~~bash
cd api
uvicorn main:app --reload
~~~

### 5. Run Frontend
Open a new terminal from the project root:
~~~bash
cd frontend
streamlit run app.py
~~~

### 6. Run the Real-Time Kafka Streaming Path (optional)
Requires Docker Desktop and a running PostgreSQL with the `risk_scores` table (DDL in `sql/01_create_risk_scores.sql`).

~~~bash
# Start single-node Kafka KRaft broker
docker compose -f docker-compose.kafka.yml up -d --wait

# Build client & publish first 100 order events (keyed by order_id)
docker compose -f docker-compose.kafka.yml run --rm --build kafka-client python kafka/producer.py --limit 100

# Consume events, score delay risk, and write idempotently into risk_scores
docker compose -f docker-compose.kafka.yml run --rm kafka-client python kafka/risk_consumer.py --idle-exit-seconds 8

# Verify risk_scores rows in PostgreSQL
docker compose -f docker-compose.kafka.yml run --rm kafka-client python -c "import psycopg2; from config import Config; c=psycopg2.connect(dbname=Config.DB_NAME,user=Config.DB_USER,password=Config.DB_PASSWORD,host=Config.DB_HOST,port=Config.DB_PORT); cur=c.cursor(); cur.execute('SELECT COUNT(*), COUNT(DISTINCT order_id) FROM risk_scores;'); print(cur.fetchone())"

# Stop Kafka when done
docker compose -f docker-compose.kafka.yml down
~~~

---

## ✅ Verified Streaming Results

- Broker: single-node Apache Kafka 3.9.0 (KRaft) healthy.
- Producer: 100 `order_id`-keyed events published to `olist-order-events` across 3 partitions.
- Consumer: initial run inserted 100 risk scores; replay run inserted **0** duplicates (idempotency verified).
- Offset safety: Kafka offsets committed only after the PostgreSQL commit.
- DB check: `risk_scores` has 100 rows and 100 distinct `order_id`s.

---

## 📈 Future Improvements

* 🔄 Automated model retraining pipeline (scheduled orchestration)
* 📦 Batch prediction export for operations teams
* 📊 Enhanced analytics dashboard driven by live `risk_scores`
* ☁️ Production-grade cloud deployment (managed Kafka + managed PostgreSQL)
* 📉 Model monitoring and drift detection
* 🔔 Alerting/webhooks when high-risk scores are written

---

## 👨‍💻 Author

**Md Shahrul Zakaria**

📧 [md.shahrul.zakaria@gmail.com](mailto:md.shahrul.zakaria@gmail.com)  
🔗 LinkedIn: https://www.linkedin.com/in/md-shahrul-zakaria-24a805230/  
🔗 GitHub: https://github.com/bringerofdarkness

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
