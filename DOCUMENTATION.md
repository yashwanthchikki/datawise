# 📚 DataWise AI - Complete Documentation

**Transform your data into insights with natural language - No SQL knowledge required!**

---

## 📖 Table of Contents

1. [Quick Overview](#quick-overview)
2. [Installation & Setup](#installation--setup)
3. [Features & Capabilities](#features--capabilities)
4. [Usage Guide](#usage-guide)
5. [Architecture](#architecture)
6. [Tech Stack](#tech-stack)
7. [Project Structure](#project-structure)
8. [Development Phases](#development-phases)
9. [Troubleshooting](#troubleshooting)
10. [Next Steps & Deployment](#next-steps--deployment)

---

## 🎯 Quick Overview

**DataWise AI** is an AI-powered data analysis platform that lets you analyze your data using natural language. Upload your CSV, Excel, or JSON files, ask questions in plain English, and get instant insights, visualizations, and professional reports.

### Perfect for:
- 📊 Data Analysts seeking faster analysis
- 💼 Business Users without SQL knowledge
- 🎓 Students learning data science
- 🚀 Startups needing quick insights

### Latest Improvements ✅
- ✨ **Auto-Save to Database** - Datasets save immediately when uploaded
- 🧠 **Auto-Generate AI Insights** - Reports automatically generate insights
- 📄 **Professional PDF Reports** - Beautiful styling with AI-powered insights
- 👤 **Smart User Management** - Automatic demo_user creation

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.10 or higher
- PostgreSQL 15+
- Google Gemini API Key ([Get free key](https://aistudio.google.com/app/apikey))

### Step-by-Step Installation

```bash
# 1. Clone the repository
git clone https://github.com/Kishor129129/datawise_ai.git
cd datawise_ai

# 2. Create virtual environment
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up PostgreSQL database
# Create database named 'datawise_ai'
# Then run:
python database/init_database.py

# 5. Configure environment variables
# Create .env file with:
GEMINI_API_KEY=your_key_here
DB_HOST=localhost
DB_PORT=5432
DB_NAME=datawise_ai
DB_USER=postgres
DB_PASSWORD=your_password

# 6. Run the application
streamlit run app.py
```

The app will open at `http://localhost:8501`

---

## ✨ Features & Capabilities

### 1. 💬 Natural Language Queries
Ask questions in plain English instead of writing SQL:
- "What are the top 10 customers by revenue?"
- "Show me sales trends for last quarter"
- "Which products have declining sales?"

### 2. 🤖 AI-Powered Insights
Automatic discovery of:
- 📈 Trends and patterns
- ⚠️ Anomalies and outliers detected via IQR/Z-score
- 🔍 Correlations between variables
- 💡 Actionable recommendations

### 3. 📊 Smart Visualizations
- Auto-generated charts from queries
- Interactive plots with Plotly
- Multiple chart types (line, bar, scatter, box plots)
- One-click export

### 4. 💭 Conversational Chat
- Multi-turn conversations with context awareness
- Semantic search with ChromaDB
- Chat history tracking
- RAG (Retrieval Augmented Generation) powered responses

### 5. 📄 Professional Reports
- PDF & Excel export
- Auto-generated summaries and statistics
- Charts and insights embedded
- Professional formatting with custom styling
- Share with stakeholders

### 6. 🔒 Secure & Reliable
- PostgreSQL backend for data persistence
- Data validation and cleaning
- Query security (SQL injection prevention)
- Error handling and logging
- Query history tracking

---

## 📖 Usage Guide

### Step 1: Upload Data
- Supports CSV, Excel (.xlsx, .xls), JSON
- Auto-validation and cleaning
- Preview with statistics
- **Auto-saved to PostgreSQL** ✨
- Dataset ID displayed for reference

Example workflow:
```
1. Go to "📁 Upload Data" tab
2. Upload Titanic-Dataset.csv
3. See "Auto-Saved to Database" status
4. Dataset ID appears automatically
```

### Step 2: Ask Questions
Natural language querying with instant results:

Examples:
- "How many records are there?"
- "Show top 5 rows"
- "What's the average age?"
- "Which category has highest sales?"
- "Compare revenue by region"

Results include:
- Natural language summary
- SQL query (in expandable section)
- Data table
- Automatic visualization

### Step 3: Chat with Your Data
- Conversational interface for exploratory analysis
- Multi-turn dialogues maintaining context
- Semantic search powered by ChromaDB
- Perfect for iterative analysis

### Step 4: Generate Insights
Automatic analysis including:
- **Key Statistics:** Mean, median, std deviation, correlations
- **Trends:** Increasing, decreasing, stable patterns
- **Anomalies:** Outliers detected via statistical methods
- **Recommendations:** Data-driven suggestions

### Step 5: Create Reports
Generate professional reports with:
- Executive Summary
- Data Overview (all columns detailed)
- Statistical Summary (all numeric columns)
- **AI-Powered Insights** (auto-generated!)
- Query History (last 10 questions)
- Recommendations

```
1. Go to "📄 Reports" tab
2. Configure: Title, AI Insights, Format (PDF/Excel)
3. Click "📄 Generate Report"
4. Download beautiful report
```

---

## 🏗️ Architecture

### Data Flow
```
1. User uploads data → Validated & stored in PostgreSQL
2. User asks question → Gemini AI converts to SQL
3. Query executed → Results formatted & visualized
4. AI analyzes → Insights, trends, anomalies detected
5. Reports generated → PDF/Excel with charts
```

### Core Components

**Frontend Layer:**
- Streamlit UI with multi-tab interface
- Real-time visualizations with Plotly
- Interactive data exploration

**AI Layer:**
- Google Gemini for NL-to-SQL conversion
- LangChain for prompt management
- Semantic understanding of queries

**Data Layer:**
- PostgreSQL for persistent storage
- ChromaDB for vector embeddings (semantic search)
- SQLAlchemy ORM for database operations

**Analysis Layer:**
- Statistical analysis (trends, correlations)
- Anomaly detection (IQR, Z-score methods)
- Insight generation with AI

**Export Layer:**
- PDF generation with ReportLab
- Excel exports with OpenPyXL
- Professional formatting and styling

---

## 🛠️ Tech Stack

### Core Technologies

| Category            | Technologies                        |
| ------------------- | ----------------------------------- |
| **Frontend**        | Streamlit, HTML/CSS                 |
| **AI/ML**           | Google Gemini AI, LangChain         |
| **Databases**       | PostgreSQL, ChromaDB (Vector Store) |
| **Data Processing** | Pandas, NumPy, PandasSQL            |
| **Visualization**   | Plotly, Matplotlib, Seaborn         |
| **Export**          | ReportLab, FPDF2, OpenPyXL          |
| **Logging**         | Loguru                              |

### Key Dependencies

```txt
streamlit==1.32.0
google-generativeai==0.4.0
langchain==0.1.11
langchain-google-genai==0.0.9
pandas==2.2.0
numpy==1.26.4
plotly==5.19.0
psycopg2-binary==2.9.9
chromadb==0.4.22
sqlalchemy==2.0.27
sentence-transformers==2.5.1
```

---

## 📁 Project Structure

```
datawise_ai/
├── app.py                      # Main Streamlit application
├── config.py                   # Configuration management
├── requirements.txt            # Python dependencies
├── .env                        # Environment variables (not in git)
├── .gitignore                  # Git ignore rules
│
├── database/                   # Database layer
│   ├── postgres_handler.py     # PostgreSQL operations
│   ├── vector_store.py         # ChromaDB vector store
│   ├── models.py               # SQLAlchemy ORM models
│   ├── schema.sql              # Database schema
│   └── init_database.py        # DB initialization script
│
├── ai_engine/                  # AI & NL processing
│   ├── gemini_handler.py       # Gemini AI wrapper
│   ├── nl_to_sql.py            # Natural Language to SQL
│   ├── query_executor.py       # Query execution engine
│   └── prompts.py              # Prompt templates
│
├── visualization/              # Charts & visualizations
│   ├── chart_generator.py      # Chart creation
│   └── chart_customizer.py     # Chart styling
│
├── insights/                   # AI insights engine
│   ├── insight_generator.py    # Orchestrates insights
│   ├── statistical_analyzer.py # Statistical analysis
│   ├── trend_analyzer.py       # Trend detection
│   └── anomaly_detector.py     # Anomaly detection
│
├── chat/                       # Conversational interface
│   ├── chat_handler.py         # Chat processing
│   └── conversation_manager.py # Context management
│
├── reports/                    # Report generation
│   ├── report_generator.py     # Report orchestration
│   ├── pdf_exporter.py         # PDF export
│   └── excel_exporter.py       # Excel export
│
├── utils/                      # Utility functions
│   ├── file_processor.py       # File upload handler
│   ├── data_validator.py       # Data validation
│   └── data_preview.py         # Data preview
│
├── sample_data/                # Sample datasets
│   ├── sales_data.csv
│   └── titanic.csv
│
├── uploads/                    # User uploaded files
├── chroma_data/                # Vector database storage
└── logs/                       # Application logs
```

---

## 🎯 Development Phases

### ✅ Completed Features (All 10 Phases Done!)

1. **Phase 1:** Project setup, config, Gemini integration ✅
2. **Phase 2:** PostgreSQL database, models, schema ✅
3. **Phase 3:** File upload (CSV/Excel/JSON), validation ✅
4. **Phase 4:** Natural Language to SQL conversion ✅
5. **Phase 5:** Interactive visualizations with Plotly ✅
6. **Phase 6:** AI insights, trend & anomaly detection ✅
7. **Phase 7:** Chat interface with ChromaDB ✅
8. **Phase 8:** PDF/Excel report generation ✅
9. **Phase 9:** Docker setup and documentation ✅
10. **Phase 10:** GitHub ready, deployment guides ✅

---

## 🆘 Troubleshooting

### Installation Issues

**Issue: "Module not found" error**
```bash
Solution: pip install -r requirements.txt
```

**Issue: "Gemini API key not found"**
```
Solution: Check .env file exists and contains:
GEMINI_API_KEY=your_key_here
```

**Issue: Port 8501 already in use**
```bash
Solution: streamlit run app.py --server.port 8502
```

### Database Issues

**Issue: PostgreSQL connection failed**
```
1. Verify PostgreSQL is running
2. Check DB credentials in .env
3. Ensure database 'datawise_ai' exists
4. Run: python database/init_database.py
```

**Issue: Database schema not initialized**
```bash
Solution: python database/init_database.py
```

### Application Issues

**Issue: Streamlit deploy fails**
1. Check requirements.txt has all packages
2. Verify secrets are configured properly
3. Check logs in Streamlit Cloud dashboard
4. Try `gemini-1.5-flash` if current model fails

**Issue: App works locally but not on cloud**
1. Update DATABASE_URL in Streamlit secrets
2. Check PostgreSQL allows external connections
3. Verify API key is valid
4. Check logs for specific errors

### Query Issues

**Issue: Natural language queries not working**
1. Verify Gemini API key is valid and has quota
2. Check table names in database
3. Ensure data is properly uploaded
4. Check query logs for SQL generation errors

**Issue: Insights not generating**
1. Ensure dataset has enough rows (minimum 10)
2. Check that numeric columns exist
3. Verify Gemini API quota
4. Check error logs in application

---

## 🚀 Next Steps & Deployment

### Local Testing Checklist
- [ ] All dependencies installed
- [ ] PostgreSQL running
- [ ] Gemini API key configured
- [ ] Database initialized
- [ ] Sample data uploaded
- [ ] Queries work correctly
- [ ] Reports generate properly
- [ ] Chat interface responsive

### Deployment Options

#### Option 1: Streamlit Cloud (Recommended)
1. Push code to GitHub
2. Use Neon.tech for PostgreSQL (free tier available)
3. Deploy to https://share.streamlit.io/
4. Configure secrets for API key and DB connection

#### Option 2: Docker Deployment
1. Build Docker image: `docker build -t datawise-ai .`
2. Run container: `docker run -p 8501:8501 datawise-ai`
3. Configure environment variables in container

#### Option 3: Traditional Hosting
1. Deploy to VPS (AWS, Azure, Google Cloud)
2. Use managed PostgreSQL service
3. Set up nginx reverse proxy
4. Configure SSL certificates

### GitHub Setup
```bash
# Initialize git (if not already)
git init
git add .
git commit -m "Initial commit - DataWise AI complete"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/datawise_ai.git
git push -u origin main
```

### Resume & Portfolio Points
- 🧠 **GenAI Integration:** Natural Language to SQL with Gemini
- 📊 **Data Analysis:** Statistical analysis, trend detection, anomaly detection
- 💻 **Full-Stack:** Frontend (Streamlit), Backend (Python), Database (PostgreSQL)
- 🤖 **RAG Implementation:** Context-aware chat with ChromaDB
- 📈 **Professional Reports:** PDF/Excel generation with custom styling
- 🚀 **Production Ready:** Error handling, validation, logging, security

---

## 📞 Resources & Support

- **GitHub Repository:** https://github.com/Kishor129129/datawise_ai
- **Live Demo:** [Your Streamlit URL]
- **Streamlit Docs:** https://docs.streamlit.io/
- **Google Gemini API:** https://ai.google.dev/
- **PostgreSQL Docs:** https://www.postgresql.org/docs/
- **LangChain Docs:** https://python.langchain.com/

---

## 📝 Additional Notes

### Security Reminders
- **NEVER commit .env file** - Add to .gitignore
- **NEVER share API keys** - Use environment variables
- **NEVER hardcode credentials** - Always use .env
- **Database passwords** - Use strong, unique passwords

### Performance Tips
- Large datasets (>100MB) may be slower
- Optimize PostgreSQL indexes for large tables
- Use pagination for data preview in UI
- Cache ChromaDB embeddings

### Best Practices
- Always validate user input
- Keep database backups
- Monitor API usage and costs
- Log all queries for debugging
- Test with sample data first

---

## ✅ Final Checklist

Before deploying to production:

- [ ] All features tested locally
- [ ] Database properly backed up
- [ ] Environment variables configured
- [ ] API keys verified and valid
- [ ] Error handling implemented
- [ ] Logging enabled
- [ ] Security review completed
- [ ] Documentation updated
- [ ] Code committed to GitHub
- [ ] Tests passed

---

**Created:** 2025  
**Status:** Production Ready ✅  
**Version:** 1.0  

**Questions?** Review specific sections above or check the README.md for quick reference.

**Ready to deploy? You've got this! 🚀**