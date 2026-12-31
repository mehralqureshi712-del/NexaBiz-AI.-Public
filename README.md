# 🛍️ NexaBiz AI

> A modular AI assistant that helps small shops clean their data, forecast sales, understand customers, plan deliveries and create offers.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?logo=streamlit&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-From_Scratch_AI-013243?logo=numpy&logoColor=white)

[Live demo](https://nexabiz-ai-zarish-shahzad.streamlit.app)

## ⚠️ Problem Statement

Small shop owners need answers and actions, not only spreadsheets.

| Problem | What happens |
|---|---|
| Messy records | Mixed date formats, duplicates and misspelled city names |
| Stock guesswork | Overstock, or missed seasonal demand |
| Lost customers | Nobody notices who stopped coming |
| Wasted trips | Delivery order is decided from memory |

## 💡 Solution

NexaBiz AI cleans the sales data, analyses it and suggests practical actions through a single web app. A dashboard shows the charts and lets users download the results.

## 🧩 Features

| Module | Purpose | Method |
|---|---|---|
| Data Cleaner | Cleans messy CSV/Excel files and reports the changes | Pandas |
| Sales Forecaster | Predicts upcoming monthly sales with a likely range | Linear regression and method testing |
| Customer Segmenter | Groups customers by buying behaviour | RFM and K-means++ |
| Sentiment Analyzer | Reads English and Roman Urdu reviews | Naive Bayes |
| Route Optimizer | Plans shorter delivery trips | A*, nearest neighbour and 2-opt |
| Business Advisor | Gives advice with reasons | Forward chaining |
| Marketing Tools | Creates offer messages, cards and QR codes | Templates |

Linear regression, K-means, Naive Bayes and A* are implemented from scratch. No paid AI API is used.

## 🔄 Data Flow

```mermaid
flowchart LR
    A[CSV / Excel] --> B[Data Cleaner]
    B --> C[Forecaster]
    B --> D[Segmenter]
    B --> E[Sentiment]
    B --> F[Route Optimizer]
    C --> G[Business Advisor]
    D --> G
    E --> G
    F --> G
    G --> H[Marketing Tools]
```

## 🏗️ Class Diagram

Every module inherits from an abstract `BaseModule`. `NexabizPipeline` runs the modules in order and passes a shared `context` dictionary between them. If one module fails, it reports the error without stopping the app.

```mermaid
classDiagram
    BaseModule <|-- DataCleaner
    BaseModule <|-- SalesForecaster
    BaseModule <|-- CustomerSegmenter
    BaseModule <|-- SentimentAnalyzer
    BaseModule <|-- RouteOptimizer
    BaseModule <|-- BusinessAdvisor
    BaseModule <|-- MarketingTools
    NexabizPipeline o-- BaseModule
    class BaseModule {
        <<abstract>>
        +check_inputs(ctx)
        +run(ctx)
        +safe_run(ctx)
    }
    class NexabizPipeline {
        +register(module)
        +run(raw_df, config)
    }
```

## 📁 Project Structure

```
NexaBiz-AI/
├── nexabiz_ai.py        # the whole application
├── requirements.txt     # libraries to install
├── README.md
└── .streamlit/
    └── config.toml      # needed for QR code offer cards
```

## 🚀 Getting Started

Requires Python 3.10 or newer.

```bash
python -m pip install -r requirements.txt
python -m streamlit run nexabiz_ai.py
```

Other commands:

```bash
python nexabiz_ai.py --demo                  # terminal demo
python nexabiz_ai.py --demo --out results    # demo and save reports
python nexabiz_ai.py --selftest              # correctness checks
```

## 🖱️ Usage

1. Choose the sample shop or upload your own file.
2. Set the shop name, city, customer groups and forecast months.
3. Select **Analyse my shop**.
4. Explore the tabs and download the results.

To use QR offer cards locally, the phone must be on the same Wi-Fi network as the computer.

## 📄 Input Format

Supported files: `.csv`, `.xlsx`, `.xls`

| Column | Required |
|---|---|
| `date`, `customer_id`, `product`, `quantity`, `unit_price` | Yes |
| `invoice_id`, `category` | No |
| `city` | No (needed for delivery routes) |
| `review` | No (needed for sentiment analysis) |

Sales forecasting needs at least 8 months of data.

## 📊 Results

```mermaid
xychart-beta
    title "Forecast accuracy (%), 240-customer sample"
    x-axis ["3-month avg", "6-month trend", "Long-term trend", "Trend + season"]
    y-axis "Accuracy (%)" 0 --> 100
    bar [64.2, 54.8, 64.1, 71.9]
```

| Test | Result |
|---|---|
| Forecast accuracy, trend and season (240-customer sample) | 71.9% |
| Review classification on generated test phrases | 96.7% |
| Comparison with scikit-learn | Same results on our test sets |
| 5-city route | 2-opt matched the brute-force best |
| Speed | 5,059 rows in under 1 second |

These results use generated data. Accuracy on real customer data may be lower.

## 🔭 Limitations and Future Work

- Train sentiment analysis on real reviews and support Urdu script.
- Use live map distances instead of the approximate 30-city map.
- Add a database and user login.
- Forecast sales for individual products.

## 👥 Team

- Mehral Qureshi
- Zarish Shahzad
- Noor Ul Eman

**Instructor:** Mr. Nafees Ahmad