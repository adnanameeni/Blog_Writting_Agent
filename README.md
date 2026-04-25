
#  LangGraph Blog Writing Agent

This project is an **AI-powered blog writing system** built using **LangGraph, Groq LLM, Tavily API, and Google Gemini (for images)** with a **Streamlit frontend**.

---

##  Features

*  AI blog planning using LangGraph
*  Web research using Tavily API
*  Automated blog writing with LLM (Groq)
*  AI image generation (Google Gemini)
*  Markdown output
*  Download blog + images as ZIP
*  Streamlit UI

---

##  Project Structure

```text
AI Agent/
│── bwa_backend.py
│── bwa_frontend.py
│── .env
│── images/
│── README.md
```

---

##  Setup Instructions

### 1. Clone repo

```bash
git clone https://github.com/your-username/langgraph-blog-agent.git
cd langgraph-blog-agent
```

---

### 2. Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Create `.env` file

```env
GROQ_API_KEY=your_groq_key
TAVILY_API_KEY=your_tavily_key
GOOGLE_API_KEY=your_google_key
```

---

## Run Project

```bash
streamlit run bwa_frontend.py
```

---

##  How it works

1. User enters topic
2. Router decides research need
3. Tavily fetches data (if needed)
4. Planner creates blog structure
5. Workers write sections
6. Images generated using Gemini
7. Final blog is displayed & downloaded

---

##  Requirements

* Python 3.10+
* Groq API key
* Tavily API key
* Google Gemini API key

---

##  Notes

* Do NOT upload `.env` to GitHub
* Do NOT upload `venv/` folder
* Images are generated locally

---

##  Output

* Markdown blog file
* AI-generated images
* ZIP download bundle


