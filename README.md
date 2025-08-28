# 🧪 MatSci-Agent: Semantic Spotter

A **Material Science Q\&A Agent** built with **LlamaIndex** to provide relevant material properties and scientific data based on user queries.

---

## 📌 Project Overview

MatSci-Agent allows users to query material science data in natural language and retrieves relevant information from a structured dataset. The system is powered by **LlamaIndex** for ingestion, indexing, storage, and query orchestration.

---

## 🚀 Features

* 📂 **Data Source**: Uses a curated `materials_data.csv` file containing materials information.
* 🔄 **Ingestion Layer**: Reads and parses the dataset with `SimpleDirectoryReader`.
* 📊 **Indexing Layer**: Converts materials into embeddings using OpenAI models.
* 💾 **Storage Layer**: Persists the index locally (`./storage`) for fast reloads.
* ❓ **Query Engine Layer**: Retrieves relevant material data for user queries.
* 🛡 **Safety Checks**: Filters unsafe queries and ensures reliable responses.

---

## 🗂 Project Structure

```
├── data/
│   └── materials_data.csv        # Curated material science dataset
├── storage/                      # Persistent index storage
├── matsci_agent.py               # Main application code
├── README.md                     # Project documentation
└── requirements.txt              # Dependencies
```

---

## ⚙️ Installation

1. Clone the repository

```bash
 git clone https://github.com/yourusername/matsci-agent.git
 cd matsci-agent
```

2. Create a virtual environment and activate it

```bash
 python -m venv venv
 source venv/bin/activate   # On Windows: venv\Scripts\activate
```

3. Install dependencies

```bash
 pip install -r requirements.txt
```

4. Add your **OpenAI API Key**

```bash
 export OPENAI_API_KEY="your_api_key"   # Linux/Mac
 setx OPENAI_API_KEY "your_api_key"     # Windows
```

---

## ▶️ Usage

Run the agent with:

```bash
python matsci_agent.py
```

Ask questions like:

```
- What are the mechanical properties of AISI 1045 Steel?
- Give me the thermal conductivity of Aluminum.
- Which materials have high tensile strength?
```

---

## 📊 System Design (Flow)

```
User Query → Ingestion Layer → Indexing Layer → Storage Layer → Query Engine → Response
```

---

## 🛠 Challenges Faced

* Designing an efficient schema for diverse material science data.
* Optimizing embeddings for domain-specific terminology.
* Handling ambiguous queries with fallback responses.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Contributors

* Your Name Rahul
