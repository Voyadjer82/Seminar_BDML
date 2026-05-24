# Mini Data Platform for Oil Production Analytics

Учебный проект по дисциплине Big Data и ML.

Проект реализует полный аналитический pipeline:

PostgreSQL → ETL → MinIO → обработка данных → ML → Superset dashboards

---

# Используемый стек

- Docker / Docker Compose
- PostgreSQL
- MinIO
- Jupyter Notebook
- Apache Superset
- Python
  - pandas
  - numpy
  - scikit-learn

---

# Структура проекта

```text
.
├── docker-compose.yml
├── notebooks/
│   └── etl.ipynb
├── postgres/
│   └── init/
├── screenshots/
├── README.md
└── .gitignore
```

# Реализованные задачи

## 1. Аналитика добычи

Реализовано:

- анализ добычи по дням
- KPI скважин
- поиск лучших и худших скважин
- анализ влияния давления и температуры

Витрины:

- mart_production
- pump_risk_scores
- deliveries_enriched

### Пример dashboard

![Production Analytics](screenshots/production_dashboard.png)

---

## 2. ML прогноз добычи

Реализовано:

- подготовка dataset
- feature engineering
- Linear Regression
- прогноз добычи
- расчёт MAE и RMSE

### Пример dashboard

![ML Forecasting](screenshots/ml_dashboard.png)

---

## 3. Predictive Maintenance

Реализовано:

- поиск аномалий через z-score
- анализ признаков перед отказом
- расчёт risk score насосов

### Пример dashboard

![Predictive Maintenance](screenshots/predictive_dashboard.png)

---

## 4. Логистика и поставки

Реализовано:

- анализ задержек
- влияние погодных условий
- расчёт cost per km
- KPI водителей

### Пример dashboard

![Logistics](screenshots/logistics_dashboard.png)

---

# Запуск проекта

## Запуск сервисов

```bash
docker compose up -d
```

---

# Используемые сервисы

| Сервис | URL |
|---|---|
| Jupyter | http://localhost:8888 |
| Superset | http://localhost:8088 |
| MinIO | http://localhost:9001 |

---
