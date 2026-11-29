<div align="center">

# 🔬 AI Pattern Discovery Laboratory

### *"Every dataset has a story — let AI tell it."*

[![Status](https://img.shields.io/badge/status-active-success?style=for-the-badge)]()
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)]()
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)]()
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)]()
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)]()

<br/>

**Upload datasets → Auto-discover hidden correlations, clusters, anomalies & nonlinear relationships → Get Google Gemini AI insights → Export beautiful reports.**

[Explore the Docs](#-how-it-works) • [View Setup Guide](#-quick-start) • [Report Bug](https://github.com/vishakha2121/ai-pattern-discovery-lab/issues) • [Request Feature](https://github.com/vishakha2121/ai-pattern-discovery-lab/issues)

</div>

---

## 🎯 The Problem

Raw datasets contain **hidden stories** — correlations nobody noticed, customer segments hidden in plain sight, anomalies that signal fraud, and nonlinear relationships that basic charts miss. Finding these manually requires deep statistical expertise and hours of exploration.

## 💡 The Solution

**AI Pattern Discovery Laboratory** automates the entire data exploration process. It acts as an X-ray machine for your datasets:

1. 📤 **Upload** a dataset (CSV/Excel).
2. ⚙️ **6 ML Pattern Engines** automatically run to find hidden structures.
3. 🤖 **Google Gemini AI** explains *what those patterns actually mean* in plain English.
4. 📊 **Interactive visualizations** (heatmaps, scatter plots) make it easy to see.
5. 📄 **Download PDF/CSV reports** to share your findings.

---

## ✨ Core Features

### 🔍 6 Pattern Discovery Engines
| Engine | What It Discovers |
| :--- | :--- |
| **Correlation Engine** | Pearson & Spearman correlations, strong feature pairs. |
| **Clustering Engine** | K-Means & DBSCAN segments, natural data groupings. |
| **Anomaly Engine** | Isolation Forest outliers, statistical anomalies. |
| **Nonlinear Engine** | Mutual information, non-linear dependencies. |
| **Distribution Engine** | Skewness, kurtosis, distribution shapes. |
| **Relationship Engine** | Feature-pair dependency mapping. |

### 🤖 AI-Powered Insights (Google Gemini)
- **Natural Language Summaries:** AI reads your dataset stats and writes a human-readable summary.
- **Pattern Explanations:** Click on any detected pattern, and Gemini explains it.
- **"Chat with Your Data":** Ask follow-up questions like *"Why are these two columns correlated?"*

### 📊 Beautiful Visualizations
- Correlation Heatmaps
- Interactive Cluster Scatter Plots
- Distribution Histograms
- Anomaly Highlights

---

## 🛠️ Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | React 18, Vite, Tailwind CSS, Framer Motion, Recharts, Axios |
| **Backend** | FastAPI, Uvicorn, SQLAlchemy, Pydantic |
| **Data Science** | Pandas, NumPy, SciPy, Scikit-learn |
| **AI Integration** | Google Gemini API (`gemini-1.5-flash`) |
| **Database** | SQLite (Development) / MySQL (Production ready) |
| **Auth & Security** | JWT (python-jose), bcrypt (passlib) |
| **Reporting** | ReportLab (PDF Generation) |

---

## 🏗️ Architecture Flow

```text
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   React UI   │─────▶│   FastAPI    │─────▶│   SQLite /   │
│  (Frontend)  │◀─────│   Backend    │◀─────│    MySQL     │
└──────────────┘      └──────┬───────┘      └──────────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
       ┌────────────┐ ┌────────────┐ ┌────────────┐
       │  Pattern   │ │  Gemini    │ │  Report    │
       │  Engines   │ │    AI      │ │ Generator  │
       └────────────┘ └────────────┘ └────────────┘

       cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Setup Environment Variables
# Create a .env file and add your Gemini API key
echo "GEMINI_API_KEY=your_api_key_here" > .env

# Run the FastAPI server
python run.py

cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev