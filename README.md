# Hybrid RAG Assistant for Invest Telangana Global Summit 2026

## Project Overview

The **Hybrid RAG Assistant for Invest Telangana Global Summit 2026** is an AI-powered document question-answering application that uses Retrieval-Augmented Generation (RAG) to provide accurate answers based on the *Invest Telangana Global Summit 2026 Report.pdf*.

The application combines keyword-based retrieval (BM25) and semantic retrieval (FAISS) to identify relevant information from the PDF. Google Gemini generates answers using the retrieved document context.

## Objectives

- Develop a data ingestion pipeline to load and process PDF documents.
- Implement fixed-size text chunking.
- Generate embeddings and store them in a FAISS vector database.
- Implement hybrid retrieval using BM25 and FAISS.
- Integrate Google Gemini for contextual answer generation.
- Build an interactive Streamlit application.
- Provide relevant document-based answers while minimizing hallucinations.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| LangChain | RAG pipeline development |
| Google Gemini | LLM for answer generation |
| PyPDF | PDF document loading |
| HuggingFace Embeddings | Text embedding generation |
| FAISS | Vector database |
| BM25 | Keyword-based retrieval |
| Streamlit | Web application interface |

## Project Architecture

1. **Data Ingestion Pipeline**
   - Load the PDF document.
   - Extract text from the PDF.
   - Split text into fixed-size chunks.
   - Generate embeddings.
   - Store embeddings in FAISS.

2. **Hybrid Retrieval Pipeline**
   - BM25 retrieves relevant documents using keyword matching.
   - FAISS retrieves relevant documents using semantic similarity.
   - Combine retrieval results to improve search quality.
   - Pass the retrieved context to the LLM.

3. **Answer Generation**
   - Google Gemini processes the user question and retrieved context.
   - Generates context-based answers.
   - Avoids answering unsupported questions using information outside the document.

4. **Streamlit Application**
   - Provides an interactive question-answering interface.
   - Accepts user questions.
   - Displays generated answers and relevant sources.

## Dataset

**Reference Document:** Invest Telangana Global Summit 2026 Report.pdf

**Source Repository:**  
https://github.com/list-tuple/Dec2026_Internship

## Project Structure

```text
Hybrid-RAG-Invest-Telangana/
│
├── data/
│   └── Invest Telangana Global Summit 2026 Report.pdf
│
├── vectorstore/
│
├── app.py
├── ingestion.py
├── retrieval.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd Hybrid-RAG-Invest-Telangana
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows:**
```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Key

Create a `.env` file in the project directory.

```env
GOOGLE_API_KEY=your_google_api_key
```

Never upload your actual API key to GitHub.

### 5. Run Data Ingestion

```bash
python ingestion.py
```

### 6. Run the Streamlit Application

```bash
streamlit run app.py
```

## Expected Output

The application allows users to ask questions related to the Invest Telangana Global Summit 2026 report.

Example questions:

- What is the main objective of the Invest Telangana Global Summit 2026?
- What are the major investment opportunities in Telangana?
- Which industries are highlighted in the report?
- What are the key initiatives discussed in the summit?
- What are the major sectors contributing to economic development?

## Evaluation Criteria

1. Task Completeness
2. Secure Coding Practices
3. Code Modularity
4. Error Handling
5. Correct Usage of LangChain APIs

## Future Enhancements

- Support multiple PDF documents.
- Improve retrieval accuracy using reranking.
- Display document page references.
- Add conversation history.
- Deploy the application to Streamlit Community Cloud.

 Author

**Harika**

