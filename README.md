<p align="center">
  <img src="https://img.shields.io/badge/🏆_Track-Agents_for_Business-gold?style=for-the-badge" alt="Track"/>
</p>

<h1 align="center">🧠 BoardAI: Multi-Agent Business Survival Advisor</h1>

<p align="center">
  <em>An AI-powered boardroom that never sleeps — 5 specialized agents debate your company's survival so you don't have to guess.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Streamlit-1.45+-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/Google_Gemini-2.5_Flash-4285F4?style=flat-square&logo=google&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Plotly-Interactive_Charts-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="Plotly"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/Agents-5_Specialized-blueviolet?style=flat-square" alt="Agents"/>
</p>

<p align="center">
  <strong>Kaggle AI Agents Capstone · Built for the "5 Days of Agents" Hackathon</strong>
</p>

---

## 📌 The Problem

Small and mid-sized businesses **fail silently**. Founders drown in spreadsheets, miss cash flow cliffs, ignore dead inventory, and discover revenue concentration risks *after* losing their biggest client. They need a boardroom of experts — but can't afford one.

## 💡 The Solution

**BoardAI** simulates an entire **AI Board of Directors** — five specialized agents that independently analyze your financials, debate survival risks, and deliver a unified verdict powered by Google Gemini 2.5 Flash.

> Upload your data. Get a boardroom-level survival assessment in seconds.

---

## 🏗️ Architecture

```mermaid
graph TB
    subgraph USER["👤 User Interface"]
        UI["Streamlit Dashboard"]
    end

    subgraph MCP["🔐 MCP Data Server"]
        DS["MCPBusinessDataServer"]
        TR["Tool Registry"]
        AL["Audit Logger"]
        PII["PII Protection"]
    end

    subgraph ENGINE["⚙️ BoardAI Engine"]
        BE["BoardAIEngine<br/>Orchestrator"]
    end

    subgraph AGENTS["🤖 Agent Skills (Decoupled)"]
        FA["💰 Finance Agent"]
        CA["💸 Cash Flow Agent"]
        IA["📦 Inventory Agent"]
        RA["⚠️ Risk Agent"]
        GA["🚀 Growth Agent"]
    end

    subgraph LLM["🧠 Decision Layer"]
        GEM["Google Gemini 2.5 Flash<br/>Executive Synthesizer"]
    end

    UI -->|"Upload Data"| DS
    DS -->|"Secure Tool Calls"| TR
    TR -->|"Filtered Data"| BE
    AL -.->|"Log Access"| DS
    PII -.->|"Sanitize"| DS
    BE -->|"Dispatch"| FA
    BE -->|"Dispatch"| CA
    BE -->|"Dispatch"| IA
    BE -->|"Dispatch"| RA
    FA -->|"Findings"| GA
    CA -->|"Findings"| GA
    IA -->|"Findings"| GA
    RA -->|"Findings"| GA
    GA -->|"Consolidated Brief"| GEM
    GEM -->|"Executive Report"| UI

    style USER fill:#e8f4f8,stroke:#2196F3,stroke-width:2px
    style MCP fill:#fce4ec,stroke:#e91e63,stroke-width:2px
    style ENGINE fill:#fff3e0,stroke:#ff9800,stroke-width:2px
    style AGENTS fill:#e8f5e9,stroke:#4caf50,stroke-width:2px
    style LLM fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px
```

---

## ✨ Features

### 🎯 Multi-Agent Intelligence

| Agent | Role | Key Metric |
|:------|:-----|:-----------|
| 💰 **Finance Agent** | Profitability health check | Net Profit Margin |
| 💸 **Cash Flow Agent** | Burn rate & runway analysis | Cash Runway (Days) |
| 📦 **Inventory Agent** | Dead stock & trapped capital | Trapped Capital ($) |
| ⚠️ **Risk Agent** | Client revenue concentration | Top Client Dependency (%) |
| 🚀 **Growth Agent** | Expansion readiness synthesis | Growth Readiness Score |

### 📊 Executive Dashboard

- **Row 1 — KPI Cards**: Health Score · Survival Score · Runway Days · Risk Score
- **Row 2 — Visualizations**:
  - 📈 Cash Inflow Area Chart (Plotly)
  - 🍩 Client Revenue Concentration Donut
  - 📊 Dead Stock Detection Bar Chart
- **Row 2 — Intelligence Tabs**:
  - 📋 **Executive Survival Report** — Gemini-powered strategic narrative
  - 🗣️ **AI Board Debate Log** — Full transparency into agent reasoning

### 🔐 Enterprise-Grade Security

- **API Key Security Gate**: Environment variables → Streamlit secrets → Sidebar input (triple fallback)
- **MCP Data Server**: Secure data gateway — agents *never* touch raw data directly
- **Tool Registry**: Role-based access control for agent data operations
- **PII Protection**: Automatic sanitization of sensitive business data
- **Audit Trail**: Complete logging of every data access and agent action

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|:------|:-----------|:--------|
| **Frontend** | Streamlit | Interactive dashboard & data upload |
| **Visualization** | Plotly | Rich interactive charts |
| **AI/LLM** | Google Gemini 2.5 Flash | Executive report synthesis |
| **Agent Framework** | Custom Python | Decoupled agent skill functions |
| **Data Layer** | MCP Server Pattern | Secure data gateway with audit |
| **Language** | Python 3.10+ | Core application logic |
| **Deployment** | Streamlit Cloud / Cloud Run | Production-ready hosting |

---

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- A [Google AI Studio](https://aistudio.google.com/) API key (Gemini 2.5 Flash)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/board-ai.git
cd board-ai

# 2. Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure API key
cp .env.example .env
# Edit .env and add your GEMINI_API_KEY
```

### Run

```bash
streamlit run app.py
```

> **💡 Tip:** You can also enter your API key directly in the app's sidebar — no `.env` file needed for quick testing.

### Using Sample Data

The `sample_data/` directory contains pre-built datasets to test all five agents immediately — no real business data required.

---

## 📁 Project Structure

```
board-ai/
├── 📄 app.py                     # Streamlit entry point & dashboard UI
├── 📄 requirements.txt           # Python dependencies
├── 📄 .env.example               # API key template
├── 📄 README.md                  # You are here
│
├── 🔐 mcp_server/
│   ├── __init__.py
│   └── data_server.py            # MCPBusinessDataServer + Tool Registry
│
├── ⚙️ engine/
│   ├── __init__.py
│   └── board_engine.py           # BoardAIEngine orchestrator
│
├── 🤖 agents/
│   ├── __init__.py
│   ├── finance_agent.py          # Net profit margin & health analysis
│   ├── cashflow_agent.py         # Burn rate & runway calculations
│   ├── inventory_agent.py        # Dead stock & trapped capital
│   ├── risk_agent.py             # Revenue concentration analysis
│   └── growth_agent.py           # Multi-agent synthesis & Gemini call
│
├── 📊 sample_data/
│   └── *.csv                     # Pre-built test datasets
│
└── 🖼️ assets/
    └── screenshots/              # Dashboard screenshots
```

---

## 📸 Screenshots

<p align="center">
  <em>🔜 Screenshots of the live dashboard will be added here.</em>
</p>

<!-- Uncomment and update paths when screenshots are available:
<p align="center">
  <img src="assets/screenshots/dashboard_kpis.png" width="90%" alt="KPI Dashboard"/>
  <br/><em>Executive KPI Cards — instant survival snapshot</em>
</p>

<p align="center">
  <img src="assets/screenshots/charts_panel.png" width="90%" alt="Charts Panel"/>
  <br/><em>Interactive Plotly visualizations — cash flow, concentration, dead stock</em>
</p>

<p align="center">
  <img src="assets/screenshots/gemini_report.png" width="90%" alt="Gemini Report"/>
  <br/><em>AI-generated Executive Survival Report powered by Gemini 2.5 Flash</em>
</p>
-->

---

## 🎓 Course Concepts Mapping

> How BoardAI demonstrates key learnings from the **Kaggle "5 Days of Agents"** curriculum.

| Day | Concept | BoardAI Implementation |
|:---:|:--------|:-----------------------|
| 1 | **Agent Fundamentals** | Each of the 5 agents is a self-contained skill function with clear input/output contracts |
| 2 | **Multi-Agent Systems** | `BoardAIEngine` orchestrates decoupled agents; Growth Agent synthesizes peer outputs |
| 3 | **Tool Use & Function Calling** | MCP Tool Registry exposes typed tool functions; agents request data through tool calls |
| 4 | **Grounding & Data Access** | `MCPBusinessDataServer` acts as the single source of truth with audit-logged access |
| 5 | **Deployment & Security** | Triple API key fallback, PII protection, audit trails, Streamlit Cloud ready |

---

## 🔍 How It Works

```mermaid
sequenceDiagram
    actor User
    participant UI as Streamlit UI
    participant MCP as MCP Data Server
    participant Engine as BoardAI Engine
    participant Agents as Agent Skills
    participant Gemini as Gemini 2.5 Flash

    User->>UI: Upload business data
    UI->>MCP: Register data (audit logged)
    MCP->>MCP: Validate & sanitize (PII check)
    UI->>Engine: Trigger analysis
    Engine->>MCP: Request data via Tool Registry

    par Parallel Agent Execution
        Engine->>Agents: 💰 Finance analysis
        Engine->>Agents: 💸 Cash Flow analysis
        Engine->>Agents: 📦 Inventory analysis
        Engine->>Agents: ⚠️ Risk analysis
    end

    Agents-->>Engine: Individual findings
    Engine->>Agents: 🚀 Growth synthesis (all findings)
    Agents->>Gemini: Consolidated brief
    Gemini-->>UI: Executive Survival Report
    UI-->>User: Dashboard + Report + Debate Log
```

---

## 🧪 Agent Deep Dive

<details>
<summary><strong>💰 Finance Agent</strong> — Profitability Health</summary>

- **Input**: Revenue streams, expense categories
- **Metric**: Net Profit Margin = `(Revenue - Expenses) / Revenue × 100`
- **Output**: Profitability health classification (Healthy / Warning / Critical)
</details>

<details>
<summary><strong>💸 Cash Flow Agent</strong> — Survival Runway</summary>

- **Input**: Monthly cash inflows and outflows
- **Metric**: Average Monthly Burn Rate → Cash Runway (Days)
- **Output**: Months of runway remaining, burn rate trend
</details>

<details>
<summary><strong>📦 Inventory Agent</strong> — Dead Stock Detection</summary>

- **Input**: Inventory records with turnover data
- **Metric**: Dead stock items → Trapped Capital ($)
- **Output**: List of dead stock SKUs, total capital at risk
</details>

<details>
<summary><strong>⚠️ Risk Agent</strong> — Revenue Concentration</summary>

- **Input**: Client-wise revenue breakdown
- **Metric**: Top client revenue share (%)
- **Output**: Concentration risk level, diversification recommendation
</details>

<details>
<summary><strong>🚀 Growth Agent</strong> — Expansion Readiness</summary>

- **Input**: All peer agent findings (synthesizer role)
- **Process**: Consolidates all signals → sends brief to Gemini 2.5 Flash
- **Output**: Executive Survival Report with Go / No-Go expansion verdict
</details>

---

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss proposed changes.

```bash
# Fork → Clone → Branch → Code → PR
git checkout -b feature/amazing-agent
git commit -m "feat: add amazing new agent skill"
git push origin feature/amazing-agent
```

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Siva Ganesh**

Built with ❤️ for the **Kaggle AI Agents Capstone** — *5 Days of Agents Hackathon*

---

<p align="center">
  <strong>⭐ If BoardAI impressed you, star this repo! ⭐</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built_with-Google_Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Built with Gemini"/>
  <img src="https://img.shields.io/badge/Made_for-Kaggle_Hackathon-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"/>
</p>
