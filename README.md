# SIH26006 - Development of an Intelligent Freight Forecasting Model for Optimized Vessel Chartering and Bulk Cargo Procurement from overseas to East Coast of India

[![Smart India Hackathon 2026](https://img.shields.io/badge/SIH-2026-blue.svg)](https://sih.gov.in)
[![Category](https://img.shields.io/badge/Category-Software-emerald.svg)](https://sih.gov.in)
[![Ministry / Org](https://img.shields.io/badge/Organization-Ministry%20of%20Steel-indigo.svg)]()
[![Theme](https://img.shields.io/badge/Theme-Transportation%20&amp;%20Logistics-purple.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Rail%20Operations%20&%20Dynamic%20ETA%20AI-orange.svg)]()

---

## 🎯 Problem Statement Overview
- **Problem Statement ID:** `SIH26006`
- **Title:** Development of an Intelligent Freight Forecasting Model for Optimized Vessel Chartering and Bulk Cargo Procurement from overseas to East Coast of India
- **Sponsoring Organization:** Ministry of Steel
- **Department:** SAIL
- **Category:** Software
- **Theme:** Transportation & Logistics

### 📖 Official Description
Background:The current approach to vessel chartering for bulk cargo procurement to India's East Coast ports often involves daily market exploration, leading to reactive decision-making and likely missed opportunities for cost savings and efficiency. The highly volatile nature of global freight markets, coupled with varying supply and demand dynamics from key origins like Australia, the US, Mozambique, Russia and Indonesia, makes it challenging to identify optimal entry points for short-term or mid-term charter contracts. Furthermore, without a robust future forecasting mechanism, determining the most suitable vessel type (e.g., Handysize, Supramax, Panamax,Capesize) for specific cargo parcels and routes, while accounting for port infrastructure limitations at both origin and destination, results in suboptimal utilization and increased idle time. This manual, market-dependent approach requires analytics to mitigate risks associated with freight fluctuations and port-specific constraints, directly impacting overall logistics costs and supply chain reliability. Detailed Description:The problem statement addresses the critical need for a sophisticated freight forecasting model to revolutionize vessel chartering and bulk cargo procurement for East Coast Indian ports. Currently, our operations are heavily reliant on daily engagements with the freight market. This traditional method leads to several inefficiencies: a lack of predictive insight into future freight rates, making it difficult to secure favorable short-term or mid-term charter contracts; an inability to proactively identify the optimal time to enter the market for specific vessel types and cargo sizes; and significant challenges in minimizing vessel idle time due to inadequate planning regarding port-specific infrastructure restrictions.For instance, procuring bulk cargo (such as coal) from Australia, the US,Mozambique, and Indonesia presents unique logistical challenges. Each origin-destination pair has distinct sailing distances, trade lane dynamics, and, crucially,varying port capabilities. East Coast Indian ports, like Paradip, Vizag, Gangavaram,Gopalpur, Dhamra, Sagar- Sandheads and Haldia, each possess specific draft restrictions, berthing limitations, and cargo handling capacities that dictate the maximum permissible vessel size and turnaround time.The proposed system should therefore integrate multiple data points for comprehensive analysis. This includes historical freight rate data for various vessel sizes across relevant trade routes, global economic indicators, commodity price trends, seasonal variations in demand and supply, and real-time port congestion information for both origin and destination ports. Furthermore, it must incorporate detailed infrastructure constraints of Indian East Coast ports, such as maximum LOA (Length Overall), beam, draft, and cargo handling rates, along with similar data for the loading ports in Australia, the US, Mozambique, and Indonesia.Expected Solution:The expected solution is the development and implementation of an intelligent, datadriven Freight Forecasting Model. This model should leverage advanced analytical techniques, potentially including machine learning algorithms (e.g., time series forecasting, regression models) and artificial intelligence, to predict future freight rates with a high degree of accuracy for various vessel types and trade routes. The solution should offer actionable insights by providing recommendations on:a. Optimal Market Entry Timing: Identify ideal windows to secure short-term or mid-term vessel charter contracts for specific cargo requirements, minimizing freight costs.b. Vessel Type Optimization: Recommend the most suitable vessel type (e.g.,Handysize, Supramax, Panamax, Capesize) for a given cargo volume and origin-destination pair, considering all known port infrastructure limitations at both loading and discharge ports on India's East Coast. This includes factoring in draft restrictions, LOA, and cargo handling capabilities to prevent idle time and ensure efficient turnaround.c. Idle Scenario Management: Propose strategies for minimizing vessel idle time by forecasting periods of low demand and suggesting alternative employment opportunities or optimized positioning to reduce deadheading.d. Risk Mitigation: Provide early warnings for potential market volatility, port congestion, or other disruptions that could impact chartering decisions.The model should be user-friendly, perhaps with a dashboard interface, allowing logistics managers to input cargo details, origin/destination ports, and desired contract duration to receive comprehensive freight forecasts and actionable recommendations.The ultimate goal is to move from a reactive, daily market approach to a proactive, predictive chartering strategy, leading to significant cost reductions, improved supply chain efficiency, and enhanced decision-making capabilities.Objective:Development of model to facilitate moving from multiple single spot contracts being entered into currently to short term / medium term multiple voyage contracts.

---

## 💡 Proposed Solution Architecture
Our team has engineered a comprehensive, production-ready solution tailored specifically for **Ministry of Steel**:
1. **Interactive Mission Control Dashboard (`project/index.html`):** Glassmorphic dark-mode web application featuring real-time Chart.js telemetry, interactive parameter tuning, automated simulation triggers, and exportable audit logs.
2. **FastAPI Microservice Engine (`project/app.py`):** High-throughput Python REST backend with Pydantic v2 validation, domain-specific AI anomaly scoring, cryptographic audit logs, and OpenAPI Swagger documentation.
3. **Comprehensive Technical Whitepaper (`project/solution.md`):** Complete architectural breakdown, mathematical formulations, PostgreSQL + PostGIS DDL schemas, and deployment topologies.
4. **Automated Test Suite (`project/test_app.py`):** Built-in unit and integration tests verifying all REST endpoints.
5. **Turnkey Containerization (`project/Dockerfile` & `project/docker-compose.yml`):** Ready for one-command deployment on Docker / Kubernetes.

---

## 🚀 Quick Start Guide

### Option 1: Instant Browser Demo (Zero Setup)
Simply open `project/index.html` in any modern web browser or serve it locally:
```bash
cd "SIH26006 - Development of an Intelligent Freight Forecasting Model for Optimized/project"
python -m http.server 8080
```
Open [http://localhost:8080](http://localhost:8080) to access the command center.

### Option 2: Run Full Python FastAPI Microservice
```bash
cd "SIH26006 - Development of an Intelligent Freight Forecasting Model for Optimized/project"
pip install -r requirements.txt
python app.py
```
- API Server: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- Interactive OpenAPI Docs: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### Option 3: Run Automated Tests
```bash
cd "SIH26006 - Development of an Intelligent Freight Forecasting Model for Optimized/project"
pytest test_app.py -v
```

---

## 📂 Project Repository Structure
```plaintext
SIH26006 - Development of an Intelligent Freight Forecasting Model for Optimized/
├── README.md                           # Main problem statement pitch & guide
├── problem_statement.json              # Official SIH 2026 metadata
└── project/
    ├── index.html                      # Interactive Dark-Mode Glassmorphism Web App
    ├── app.py                          # FastAPI REST API Microservice
    ├── test_app.py                     # Pytest automated test suite
    ├── solution.md                     # Deep-dive 8-section technical whitepaper
    ├── requirements.txt                # Python backend dependencies
    ├── Dockerfile                      # Production Docker container definition
    ├── docker-compose.yml              # Multi-container orchestration
    └── README.md                       # Project execution manual
```
