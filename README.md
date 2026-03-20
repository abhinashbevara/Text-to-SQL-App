# 📊 Text-to-SQL App (LangChain + Ollama + Streamlit)

An end-to-end **Text-to-SQL application** that allows users to interact with a database using natural language.
This project converts user questions into SQL queries using a local LLM and executes them on a SQLite database.

---

## 🚀 Features

* 🔍 Convert natural language → SQL queries
* 🧠 Uses LLM (Ollama) for query generation
* 🗄️ SQLite database integration
* ⚡ Built using LangChain LCEL pipeline
* 📊 Interactive UI with Streamlit
* 🛡️ Basic query safety (only SELECT queries)

---

## 🧠 Tech Stack

* **Frontend:** Streamlit
* **Backend:** Python
* **LLM Framework:** LangChain
* **Model Provider:** Ollama (Local LLM)
* **Database:** SQLite

---

## 📂 Project Structure

```
text-to-sql/
│── app.py
│── student_grades.db
│── requirements.txt
│── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```
git clone https://github.com/your-username/text-to-sql.git
cd text-to-sql
```

### 2. Create virtual environment (optional but recommended)

```
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3. Install dependencies

```
pip install -r requirements.txt
```

---

## 🤖 Setup Ollama (Important)

Install Ollama and pull a model:

```
ollama pull phi
```

Start Ollama:

```
ollama serve
```

> ⚠️ Note: If you have high RAM, you can use `llama3`.
> For low-end systems, use `phi` or `tinyllama`.

---

## ▶️ Run the Application

```
streamlit run app.py
```

Then open:

```
http://localhost:8501
```

---

## 💡 Example Queries

* Who scored the highest in Math?
* List all students with grade A
* Show average score for each subject
* Who scored below 70?

---

## ⚠️ Limitations

* Accuracy depends on the LLM used
* Smaller models may generate incorrect SQL occasionally
* Only supports simple database schema

---

## 🔥 Future Improvements

* Chat-style interface
* Query history tracking
* Export results (CSV/Excel)
* SQL validation & auto-correction
* Deployment on cloud

---

## ⭐ Acknowledgements

* LangChain
* Ollama
* Streamlit

---

## 📌 Note

This project demonstrates how LLMs can be integrated with databases to build intelligent data querying systems using natural language.

## Contact
* B.ABHINASH
* abhibevera06@gmail.com
