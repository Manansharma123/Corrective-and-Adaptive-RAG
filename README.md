# RAG Suite - Intelligent Retrieval-Augmented Generation Using LangGraph

A collection of advanced **RAG (Retrieval-Augmented Generation)** systems that combine **document retrieval, LLM reasoning, and agent-like decision-making** to provide accurate, adaptive, and context-aware responses.  
 

---

## 🌟 Features  
- 📄 **RAG-based QA**: Query PDF or text documents using embeddings and vector search  
- 🧠 **Agentic Flow**: Decision edges (`grade → rewrite → generate`) for intelligent control flow  
- 🔀 **Adaptive RAG**: Dynamically adjusts retrieval/generation strategy based on query complexity  
- ✅ **Corrective RAG**: Self-corrects by refining answers iteratively for better accuracy  
- 🔍 **Search Integration**: Extend responses with web search for real-time knowledge  
- 💬 **Conversational Memory**: Maintains session history for contextual answers  
- ⚡ **LLM Orchestration**: Powered by **LangChain**, **LangGraph**, **Groq LLMs**, and **HuggingFace embeddings**  

---

## 📦 Installation  

### 1. Clone the repository  
```bash
git clone https://github.com/your-username/Corrective-and-Adaptive-RAG.git
cd AgenticRAG
```  

### 2. Create Conda environment  
```bash
conda create -n agenticrag python=3.10 -y
conda activate agenticrag
```  

### 3. Install dependencies  
```bash
pip install -r requirements.txt
```  

---

## 🔑 Configuration  

1. **Groq API Key**  
   Get your API key from [Groq Console](https://console.groq.com/).  
   Export it as an environment variable:  
   ```bash
   export GROQ_API_KEY=your_api_key_here   # Mac/Linux
   setx GROQ_API_KEY "your_api_key_here"   # Windows
   ```  

2. **Embeddings**  
   By default, uses **HuggingFace `all-MiniLM-L6-v2`**.  

3. (Optional) Create `.env` file for config:  
   ```
   GROQ_API_KEY=your_api_key_here
   CHUNK_SIZE=600
   CHUNK_OVERLAP=150
   ```  

---

## ▶️ Usage  

Run any of the RAG notebooks:  

```bash
jupyter notebook AgenticRAG.ipynb      # Agentic Flow RAG
jupyter notebook AdaptiveRAG.ipynb     # Adaptive Strategy RAG
jupyter notebook CorrectiveRAG.ipynb   # Corrective Self-Refining RAG
```  

Or export to `.py` and run:  
```bash
python main.py
```  

---

## 📂 Project Structure  

```
AgenticRAG/
├── AgenticRAG.ipynb        # Agentic flow with grade → rewrite → generate
├── AdaptiveRAG.ipynb       # Adaptive retrieval & generation strategy
├── CorrectiveRAG.ipynb     # Self-corrective RAG pipeline
├── requirements.txt        # Dependencies
├── README.md               # Project documentation
└── data/                   # (Optional) Place your documents here
```  

---

## ⚙️ Modes  

### 🔹 Agentic RAG  
- Retrieval + decision-based flow  
- Steps: **Grade → Rewrite → Generate**  

### 🔹 Adaptive RAG  
- Dynamically adjusts retrieval strategy (e.g., broader/narrower search)  
- Switches between summarization and detailed reasoning  

### 🔹 Corrective RAG  
- Generates an initial response  
- Grades & corrects iteratively until an improved answer is produced  

---

## 🔬 Technical Details  
- **LLM**: Groq models (`mixtral-8x7b`, `gemma2-9b-it`, etc.)  
- **Embeddings**: HuggingFace `all-MiniLM-L6-v2`  
- **Vector Store**: FAISS  
- **Document Processing**: Recursive splitting (`chunk_size=600`, `overlap=150`)  
- **Framework**: LangChain + LangGraph  

---

## 🛠 Troubleshooting  
- **Model Decommissioned**: Use supported Groq models → see [Groq Docs](https://console.groq.com/docs/models)  
- **API Key Error**: Check `GROQ_API_KEY` is set correctly  
- **Large PDFs**: Keep under 50MB for smooth processing  

---

## 🙏 Acknowledgments  
- [LangChain](https://www.langchain.com/)  
- [LangGraph](https://github.com/langchain-ai/langgraph)  
- [Groq](https://groq.com/)  
- [HuggingFace](https://huggingface.co/)  
 
