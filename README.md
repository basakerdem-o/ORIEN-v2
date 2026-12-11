![ORIEN v2.0 Enterprise Cockpit](dashboard_preview.png)

[![Live Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://orien-v2-ikbmhcszxm7ucwwqnytc2d.streamlit.app)

<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="docs/images/orien_logo_dark.png"
    >
    <source
      media="(prefers-color-scheme: light)"
      srcset="docs/images/orien_logo_light.png"
    >
    <img
      src="docs/images/orien_logo_light.png"
      alt="ORIEN Logo"
      width="550"
    >
  </picture>
</p>

# ORIEN (v2.0)

*Operational Reasoning & Intelligent Engine Network*

An AI-Powered **Enterprise Hybrid Decision Intelligence & Risk Governance Platform**

🇹🇷 *Türkçe Sürüm:* [README_TR](docs/README_TR.md)

---

# Overview

ORIEN (Operational Reasoning & Intelligent Engine Network) is an AI-powered **Enterprise Hybrid Decision Intelligence & Risk Governance Platform** designed to transform structured data into meaningful, explainable, and actionable business decisions.

Unlike traditional analytics tools, ORIEN combines:

- data loading,
- data validation,
- data preprocessing,
- statistical analysis,
- machine learning,
- risk assessment,
- explainability,
- department-specific business evaluations,
- company-level decision intelligence,
- holding-level portfolio analysis,
- KVKK / GDPR PII masking and prompt injection security governance,
- hybrid AI synthesis (Groq cloud inference + Ollama local fallback),
- interactive executive decision cockpit (`Streamlit`),
- bilingual executive AI reporting (`EN` / `TR`),
- and automated report generation

within a unified decision-support workflow.

Rather than analyzing only individual entities, ORIEN provides a complete decision intelligence pipeline capable of evaluating both **single companies** and **entire holding structures**, allowing executive teams to make transparent, explainable, and data-driven strategic decisions.

Its modular architecture makes it industry-independent and easily adaptable to a wide range of business environments.

---

# Why ORIEN?

Organizations generate large volumes of operational data every day. However, converting that data into reliable, explainable, and actionable decisions often requires multiple disconnected tools and manual interpretation.

ORIEN unifies this process into a single platform that:

- analyzes operational data,
- identifies potential risks,
- evaluates business departments independently,
- compares companies across an entire holding structure,
- protects sensitive personal and financial identifiers via **KVKK / GDPR PII masking** and **Prompt Injection guards**,
- interprets results using **Explainable Artificial Intelligence** with hybrid cloud/local resilience,
- prioritizes strategic risks,
- and provides both an **interactive governance cockpit** and **automated executive-ready reports**.

The objective is not only to detect risks, but also to explain why they occur, prioritize them, ensure data privacy compliance, and provide decision-makers with trustworthy, transparent, and actionable insights.

---

# Key Features

- Modular and scalable architecture
- Industry-independent design
- End-to-end Decision Intelligence workflow
- Interactive **Enterprise Decision Cockpit** (`Streamlit` UI)
- Company-level analysis
- Holding-level portfolio analysis
- Multi-company processing pipeline
- Automated data validation and preprocessing
- Statistical analysis engine
- Machine learning integration
- Risk scoring system
- Explainable AI evaluations
- Department-specific business analysis
- **KVKK / GDPR PII Masking Engine** (TCKN, IBAN, Email, Phone redaction)
- **Prompt Injection Guard** runtime protection & simulator
- **Hybrid AI Architecture** (Groq Cloud API + Ollama `qwen2.5:0.5b` local fallback)
- AI Context Builder
- Prompt Builder
- Response Parser
- Report Writer
- Bilingual (`EN` / `TR`) AI-powered executive reporting
- Markdown, PDF, JSON, TXT, and visual chart generation
- Model persistence (`.pkl`)
- Support for multiple AI providers
- Microsoft AI Foundry-ready architecture
- Infrastructure prepared for Azure, Microsoft Fabric, and Copilot integration

---

# Workflow

    Input Data
         │
         ▼
    Data Validation
         │
         ▼
    Data Preprocessing
         │
         ▼
    Data Analysis
         │
         ▼
    Statistical Engine
         │
         ▼
    Machine Learning
         │
         ▼
    Risk Engine
         │
         ▼
    Decision Engine
         │
         ▼
    Explainability
         │
         ▼
    Company Business Evaluations
         │
         ▼
    Holding Business Evaluations
         │
         ▼
    KVKK / GDPR PII Masking & Prompt Injection Guard
         │
         ▼
    AI Context Builder
         │
         ▼
    Prompt Builder
         │
         ▼
    Hybrid AI Analysis (Groq Cloud + Ollama Local Fallback)
         │
         ▼
    Response Parser
         │
         ▼
    Report Writer & Interactive Cockpit
         │
         ├──► Interactive Governance Cockpit (app.py)
         └──► Markdown • PDF • JSON • TXT • Charts

---

# Project Structure

    ORIEN/
    │
    ├── .streamlit/
    │   └── config.toml
    │
    ├── ai/
    │   ├── context_builder.py
    │   ├── prompt_builder.py
    │   ├── response_parser.py
    │   ├── report_writer.py
    │   └── runner.py
    │
    ├── business/
    │   ├── accounting/
    │   ├── finance/
    │   ├── hr/
    │   ├── inventory/
    │   ├── legal/
    │   ├── management/
    │   ├── marketing/
    │   ├── operations/
    │   ├── public_relations/
    │   ├── research_development/
    │   └── runner.py
    │
    ├── data/
    ├── docs/
    │   ├── images/
    │   ├── README_TR.md
    │   ├── System_Architecture.md
    │   └── System_Architecture_TR.md
    │
    ├── engine/
    │   ├── data_loader.py
    │   ├── data_validator.py
    │   ├── preprocessing.py
    │   ├── data_analysis.py
    │   ├── statistics_engine.py
    │   ├── machine_learning.py
    │   ├── risk_engine.py
    │   ├── decision_engine.py
    │   ├── explainability.py
    │   ├── report_generator.py
    │   └── utils.py
    │
    ├── integrations/
    │   ├── groq/
    │   └── microsoft/
    │
    ├── models/
    │   └── orien_risk_model.pkl
    │
    ├── reports/
    │
    ├── .env
    ├── .gitignore
    ├── app.py
    ├── config.py
    ├── main.py
    ├── requirements.txt
    └── README.md

---

# Sample Dataset

| Entity | Revenue | Cost | Satisfaction | Incidents |
|---------|--------:|-----:|-------------:|----------:|
| E001 | 42,000 | 30,000 | 92 | 0 |
| E002 | 68,000 | 52,000 | 78 | 1 |
| E003 | 51,000 | 50,000 | 65 | 2 |
| E004 | 83,000 | 90,000 | 48 | 3 |
| E005 | 36,000 | 25,000 | 85 | 1 |

---

# Business Modules

ORIEN can independently evaluate the following business functions:

- Finance
- Accounting
- Operations
- Human Resources
- Inventory
- Legal
- Marketing
- Public Relations
- Research & Development
- Management

Each module applies its own evaluation logic, and the results are interpreted by the AI and surfaced live inside the cockpit to contribute to both **company-level** and **holding-level** decision-making processes.

---

# Company & Holding Intelligence

ORIEN performs decision intelligence at two different organizational levels.

## Company Level

Each company is analyzed independently through the complete decision pipeline, including:

- Data Validation
- Statistical Analysis
- Machine Learning
- Risk Assessment
- Department Evaluations
- Explainability
- AI Recommendations

## Holding Level

After individual company analyses are completed, ORIEN aggregates all company outputs to produce executive-level insights such as:

- Portfolio-wide risk assessment
- Cross-company comparison
- Strategic prioritization
- Executive recommendations
- Holding AI Report

---

# AI Decision & Governance Pipeline

The AI and security layer in ORIEN v2.0 follows the steps below:

1. Receives processed Engine outputs.
2. Evaluates company risk analysis.
3. Combines department evaluations.
4. Aggregates holding-level findings.
5. Builds a unified AI Context.
6. Applies **KVKK / GDPR PII Masking** and **Prompt Injection Guard** policies.
7. Creates optimized, evidence-constrained prompts.
8. Sends the sanitized context to the primary cloud AI provider (**Groq**) with automatic local fallback (**Ollama**).
9. Parses AI responses and renders live executive synthesis in the cockpit.
10. Produces executive-ready Markdown, PDF, JSON, TXT, and visual chart reports.

---

# Technology Stack

ORIEN brings together modern data analytics, security governance, and artificial intelligence technologies within a modular architecture.

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| Pandas | Data processing |
| NumPy | Numerical computing |
| Scikit-learn | Machine learning |
| Joblib | Model persistence |
| Streamlit | Interactive enterprise cockpit UI |
| Groq API | Cloud LLM integration |
| Ollama (`qwen2.5:0.5b`) | Local offline LLM fallback |
| Regex Security Guard | KVKK / GDPR PII masking & prompt injection defense |
| Microsoft AI Foundry | Enterprise AI integration readiness |
| Azure | Cloud deployment readiness |
| Microsoft Fabric | Data platform integration readiness |
| Microsoft Copilot | AI-assisted workflow readiness |

---

# Example Output

Example analysis generated by ORIEN:

    ===========================================================
                     ORIEN EXECUTIVE ANALYSIS REPORT
    ===========================================================

    Portfolio Risk Level : MEDIUM
    Companies Analyzed   : 11
    Departments Evaluated: 10

    Risk Distribution
    -----------------
    LOW       : 3
    MEDIUM    : 5
    HIGH      : 2
    CRITICAL  : 1

    Company Summary
    ---------------
    - Company A : Medium Risk
    - Company B : High Risk
    - Company C : Low Risk
    ...

    Department Highlights
    ---------------------
    Finance              : Stable
    Accounting           : Stable
    Operations           : High Attention
    Human Resources      : Normal
    Inventory            : Moderate
    Legal                : Stable
    Marketing            : Moderate
    Public Relations     : Stable
    Research & Development : Moderate
    Management           : Executive Review

    AI Executive Summary
    --------------------
    The holding demonstrates generally stable operational performance.
    Several companies require closer operational monitoring due to elevated
    risk scores. Overall financial indicators remain healthy, while operational
    and customer-related metrics should be prioritized to reduce future risk.

    Strategic Recommendations
    -------------------------
    - Prioritize companies with High and Critical risk.
    - Improve operational efficiency.
    - Increase customer satisfaction initiatives.
    - Continue monitoring financial performance.
    - Review resource allocation across the portfolio.

    ===========================================================

---

# Outputs

After the analysis is completed, ORIEN generates:

- Data validation results
- Statistical analysis
- Machine learning predictions
- Risk assessments
- Explainability results
- Department evaluations
- Company AI Reports (`EN` & `TR`)
- Holding AI Report (`EN` & `TR`)
- Executive recommendations
- Interactive cockpit views
- Markdown report
- PDF report
- JSON report
- TXT report
- Trained machine learning model (.pkl)

Generated reports are stored in the **reports/** directory, while trained machine learning models are stored in the **models/** directory.

---

# Design Principles

ORIEN is built around the following core principles:

- Modularity
- Scalability
- Explainability
- Privacy-by-Design (KVKK / GDPR PII Masking)
- Hybrid AI Resilience (Cloud + Local Fallback)
- Maintainability
- Reusability
- Industry-independent architecture
- Enterprise-ready system design
- AI-first development philosophy
- Clean and readable code

---

# Roadmap

## Completed

- Modular project architecture
- Data validation system
- Data preprocessing
- Statistical analysis engine
- Machine learning integration
- Risk assessment engine
- Decision engine
- Explainability engine
- Department-specific business evaluations
- Company-level AI analysis
- Holding-level portfolio analysis
- Executive AI reporting
- AI Context Builder
- Prompt Builder
- Response Parser
- Report Writer
- Groq integration & Local Ollama fallback
- KVKK / GDPR PII masking & Prompt Injection Guard
- Model persistence
- Markdown report generation
- PDF report generation
- JSON report generation
- TXT report generation
- Interactive web-based user interface & dashboards (`Streamlit` v2.0)
- Microsoft AI Foundry-ready architecture

---

## Planned

- Azure Cloud deployment
- Microsoft Fabric integration
- Microsoft Copilot workflows
- REST API
- Real-time data sources
- Automated model retraining
- Multi-agent architecture
- Expanded support for additional AI providers

---

# Installation

Clone the repository:

    git clone https://github.com/basakerdem-o/ORIEN.git

Navigate to the project directory:

    cd ORIEN

Install the required dependencies:

    pip install -r requirements.txt

Create a `.env` file and add the required API credentials (`GROQ_API_KEY`).

Run the interactive governance cockpit (`v2.0`):

    streamlit run app.py

Or run the batch enterprise pipeline:

    python main.py

---

# Future Improvements

Planned future enhancements include:

- Enterprise Azure deployment
- Microsoft Fabric integration
- Microsoft Copilot integration
- Real-time streaming data
- Automated model retraining
- Multi-agent AI architecture
- Expanded machine learning capabilities
- Integration with additional AI providers

---

# License

This project is currently proprietary. All rights reserved.

---

# Disclaimer

*ORIEN is an analytical decision-support and risk governance system. Generated outputs, risk scores, and AI recommendations are intended to assist executive decision-making and do not constitute formal financial, legal, or actuarial audit opinions. Statistical correlations identified by the platform do not imply causality without domain-specific verification.*

---

> *ORIEN is more than a data analysis tool. It is a modular Enterprise Hybrid Decision Intelligence & Risk Governance Platform designed to transform structured data into explainable, actionable, and AI-supported business decisions for both individual companies and enterprise-scale holding structures.*
