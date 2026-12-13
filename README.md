# 🐇 Talking Rabbitt — AI-Powered Business Intelligence Dashboard

Upload a CSV file, ask questions in plain English, and get answers with charts.
No SQL. No spreadsheet formulas.

Built with **Streamlit**, **Groq (LLM)**, **RAG with sentence embeddings**, **Pandas** and **Plotly**.

> Course project for **CS591 – Artificial Intelligence Lab**, B.Tech CSE, JIS College of Engineering.

---

## ✨ Features

- **Chat with your data** – ask questions like *"Which region has the highest sales?"*
- **Auto-RAG** – the app turns your CSV into small fact sentences (min, max, average, top categories, date range) and finds the most relevant ones for every question using semantic search
- **Automatic charts** – bar, line, pie, heatmap and bubble charts chosen by the AI
- **Profit, tax and forecast** – derived metrics from revenue and cost columns
- **What-if simulation** – sliders for corporate tax rate and growth projection
- **Guardrails** – refuses questions that are not about your data and rejects charts for columns that do not exist
- **Accounts and saved chats** – sign up, log in, and get your old conversation back
- **Sidebar filters** – date range, categories and numeric ranges
- **AI insights and suggested questions** – one-click summary and question chips
- **Export** – download the chat as CSV
- **Light and dark theme**

---

## 🧠 How It Works

```
CSV file
   │
   ▼
Pandas DataFrame ──► Filters ──► Data summary
   │                                  │
   ▼                                  │
Auto-RAG fact chunks                  │
   │  (embedded with all-MiniLM-L6-v2)│
   ▼                                  ▼
Top-2 similar chunks  ───────►  Prompt  ──►  Groq LLM (JSON reply)
                                                  │
                                                  ▼
                                    Validation (guardrail)
                                                  │
                                                  ▼
                                   Plotly chart + answer + insight
```

1. The CSV is profiled and summarised.
2. Fact sentences are generated and embedded.
3. Your question is embedded and compared by cosine similarity with the facts.
4. The best facts, the data summary and recent chat go to the LLM.
5. The LLM replies with JSON (answer, chart type, axes, insight).
6. The reply is validated, then drawn as a chart.

---

## 🧰 Tech Stack

| Part | Tool |
|---|---|
| UI | Streamlit |
| Data | Pandas, NumPy |
| Charts | Plotly (+ statsmodels for trendlines) |
| LLM | Groq API, model `openai/gpt-oss-120b` |
| Embeddings | Sentence-Transformers, `all-MiniLM-L6-v2` |
| Storage | `users.json` (accounts and chat history) |

---

## 🚀 Getting Started

### 1. Requirements

- Python **3.10 or newer**
- A free **Groq API key** from <https://console.groq.com>
- Internet connection (the embedding model is downloaded on first run, about 90 MB)

### 2. Clone the project

```bash
git clone https://github.com/dhrubamarik/talking-rabbitt-bi.git
cd talking-rabbitt-bi
```

### 3. Create a virtual environment

**Windows**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Set your Groq API key (choose one)

**Option A – environment variable (recommended)**

Windows (PowerShell):
```powershell
$env:GROQ_API_KEY="your_key_here"
```
macOS / Linux:
```bash
export GROQ_API_KEY="your_key_here"
```

**Option B – paste the key in the app sidebar** after it starts.

### 6. Run the app

```bash
streamlit run app.py
```

Your browser opens at <http://localhost:8501>.
(If your main file has a different name, use that name instead of `app.py`.)

---

## 📖 How to Use

1. **Sign in.** A default account is created on first run: username `admin`, password `password123`. Better: open the **Create Account** tab and register your own.
2. In the sidebar, paste your **Groq API key** (if you did not set the environment variable).
3. Upload a **CSV file**.
4. Look at the KPI cards, then click a suggested question or type your own.
5. Try the **Simulation Models** sliders and ask about profit, tax or forecasts.
6. Log out when done. Your chat is saved and will come back next time you log in.

### Example questions

- "Which product category has the highest sales?"
- "Show profit by region"
- "What is the average value of each numeric column?"
- "Forecast revenue for next year"
- "Show a correlation heatmap"

### Tips for your CSV

- Include a **revenue/sales** column and a **cost/expense** column to get profit and tax answers.
- Include a **date** column for trends and forecasts.
- Use clear column names such as `Sales`, `Cost`, `Region`, `Order Date`.

---

## 📁 Project Structure

```
talking-rabbitt-bi/
├── app.py              # Complete Streamlit application
├── requirements.txt    # Dependencies
├── README.md           # This file
└── users.json          # Auto-created on first run (do not commit)
```

---

## 🔒 Security Notes

- Passwords are stored as SHA-256 hashes in `users.json`. This is fine for learning, but use salted hashing (bcrypt/argon2) and a real database for production.
- **Change or delete the default `admin` account** before sharing or deploying the app.
- Never commit your API key or `users.json`. Add this to `.gitignore`:

```
users.json
venv/
__pycache__/
.env
```

---

## ⚠️ Limitations

- One CSV file at a time; the data is held in memory.
- Forecasting is a simple growth-rate and linear-trend estimate, not a trained time-series model.
- Revenue and cost columns are found by keywords in column names. If no cost column exists, a 30% margin is assumed.
- Charts are not saved in chat history, only text.
- LLM answers can occasionally be wrong; always check important numbers.

## 🔮 Future Work

Excel and database support, ARIMA/Prophet forecasting, FAISS vector store, bcrypt and SQLite, PDF report export, voice input, Docker/cloud deployment.

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | Activate the virtual environment and run `pip install -r requirements.txt` again |
| "Provide a valid Groq API Key" | Set `GROQ_API_KEY` or paste the key in the sidebar |
| First run is slow | The embedding model is downloading; wait once, it is cached after |
| No trendline on line charts | Install `statsmodels` (`pip install statsmodels`) |
| Model not found error | Check the available model names in your Groq console and update `CHAT_MODEL` in `app.py` |

---

## 👤 Author

**Dhruba Marik**
B.Tech CSE, 5th Semester — JIS College of Engineering
GitHub: [@dhrubamarik](https://github.com/dhrubamarik)

## 📄 License

Add a license of your choice (for example MIT) before publishing.
