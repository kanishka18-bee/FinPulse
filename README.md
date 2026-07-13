# 📈 FinPulse - Financial Analytics Platform

An end-to-end financial analytics platform that integrates data from multiple financial sources, processes it through automated ETL pipelines, stores it in PostgreSQL, and delivers actionable insights through FastAPI services, React dashboards, and Power BI reports.

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791?logo=postgresql)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi)

---

## 📌 Overview

FinPulse is a full-stack financial analytics platform designed to collect, process, analyze, and visualize financial data from multiple sources.

The project demonstrates modern software engineering and data engineering practices, including:

- Automated ETL pipelines
- Multi-source data integration
- PostgreSQL database design
- RESTful API development with FastAPI
- Interactive React frontend
- Business intelligence dashboards with Power BI
- Dockerized deployment
- Machine learning–powered financial analytics

---

## 🚀 Features

- 📊 Automated ETL pipelines for financial data
- 🌍 Integration with 3+ financial data sources
- 🗄️ PostgreSQL relational database (15+ normalized tables)
- ⚡ FastAPI REST APIs
- 💹 Interactive financial dashboards
- 📈 Stock, cryptocurrency, and macroeconomic analytics
- 🤖 Machine learning modules for financial insights
- 🐳 Dockerized development environment

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Backend | FastAPI, Python |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Frontend | React |
| ETL | Python, Pandas |
| APIs | Yahoo Finance, CoinGecko, FRED |
| Visualization | Power BI |
| ML | Scikit-learn, XGBoost |
| Containerization | Docker & Docker Compose |
| Version Control | Git & GitHub |

---

## 📂 Project Structure

```text
FinPulse
│
├── backend/
│   ├── app/
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│
├── database/
│
├── powerbi/
│
├── docs/
│
├── docker-compose.yml
│
├── .env.example
│
├── README.md
│
└── LICENSE
```

---

## 📡 Data Sources

| Source | Purpose |
|---------|---------|
| Yahoo Finance | Stock market data |
| CoinGecko | Cryptocurrency market data |
| FRED | Economic indicators |

---

## 🏗️ Planned Architecture

```text
                +------------------+
                |  Yahoo Finance   |
                +------------------+
                         |
                +------------------+
                |   CoinGecko API  |
                +------------------+
                         |
                +------------------+
                |    FRED API      |
                +------------------+
                         |
                         ▼
               Automated ETL Pipelines
                         │
                         ▼
                  PostgreSQL Database
                         │
          ┌──────────────┴──────────────┐
          ▼                             ▼
      FastAPI REST API            Power BI
          │
          ▼
      React Frontend
```

---

## 📊 Planned Database

- 15+ normalized PostgreSQL tables
- Foreign key constraints
- Optimized indexing
- ETL logging
- Financial market metadata
- Historical pricing data
- User watchlists

---

## 📅 Development Roadmap

- [x] Project initialization
- [x] Docker environment
- [x] PostgreSQL setup
- [x] pgAdmin configuration
- [ ] Database schema
- [ ] ETL pipelines
- [ ] FastAPI backend
- [ ] React frontend
- [ ] Power BI dashboards
- [ ] Machine learning analytics
- [ ] Deployment

---

## 👨‍💻 Author

**Kanishka Kashyap**

GitHub: https://github.com/kanishka18-bee

LinkedIn: https://www.linkedin.com/in/kkanishka/

---

## 📄 License

This project is licensed under the MIT License.
