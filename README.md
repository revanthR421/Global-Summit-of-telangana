# 🌐 Invest Telangana Global Summit 2026
## Hybrid RAG Assistant – Intelligent Document Question Answering System

### 📌 Project Overview

**Invest Telangana Hybrid RAG Assistant** is an AI-powered document question-answering application developed using Python, Streamlit, and LangChain. It enables users to interact with the Invest Telangana Global Summit 2026 Report and retrieve accurate, context-based information through natural language queries.

The application implements a Hybrid Retrieval-Augmented Generation (RAG) architecture that combines semantic search and keyword-based retrieval to improve the relevance and accuracy of responses.

It integrates FAISS for dense vector search, BM25 for keyword retrieval, and Reciprocal Rank Fusion (RRF) to combine results from both retrieval methods. The retrieved document passages are passed to Google Gemini to generate meaningful answers with page numbers and chunk-level references.

### ✨ Key Features

- **PDF Document Processing:** Extracts text from the Invest Telangana Global Summit 2026 Report.
- **Fixed-Size Chunking:** Splits extracted content into manageable text segments with configurable overlap.
- **Semantic Search:** Uses FAISS vector indexing to identify contextually relevant information.
- **Keyword-Based Search:** Implements BM25 to retrieve documents based on important terms.
- **Hybrid Retrieval:** Combines semantic and keyword search using Reciprocal Rank Fusion.
- **AI-Powered Responses:** Uses Google Gemini to generate natural-language answers.
- **Source References:** Displays relevant page numbers and retrieved text chunks.
- **Interactive Interface:** Provides a user-friendly Streamlit chat application.
- **PDF Upload Support:** Allows users to upload their own PDF documents.
- **Index Management:** Supports creating and rebuilding the FAISS vector index.
- **Grounded Responses:** Avoids generating unsupported answers when relevant information is unavailable.

### 🛠️ Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application |
| LangChain | RAG workflow and chain integration |
| Google Gemini | AI-based answer generation |
| Gemini Embeddings | Text embedding generation |
| FAISS | Dense vector similarity search |
| BM25 | Keyword-based document retrieval |
| Reciprocal Rank Fusion | Combining retrieval results |
| PyPDFLoader | PDF text extraction |
| CharacterTextSplitter | Fixed-size text chunking |
| Python-dotenv | Environment variable management |

### 🏗️ System Architecture

The application follows a modular architecture consisting of the following stages:

**1. Document Collection**
- Downloads the reference PDF using its configured HTTPS URL.
- Supports manual PDF uploads through the Streamlit sidebar.
- Validates downloaded and uploaded PDF files.

**2. Text Extraction and Processing**
- Extracts text from PDF pages using PyPDFLoader.
- Divides the extracted content into fixed-size chunks.
- Maintains page information and chunk identifiers as metadata.

**3. Embedding and Vector Indexing**
- Generates document embeddings using `models/gemini-embedding-001`.
- Stores the embeddings in a FAISS vector database.
- Persists the index locally for subsequent retrieval.

**4. Hybrid Information Retrieval**
- Performs dense retrieval using FAISS.
- Performs sparse keyword retrieval using BM25.
- Combines the retrieved results through Reciprocal Rank Fusion (RRF).
- Selects the most relevant document chunks for answering questions.

**5. Answer Generation**
- Passes retrieved context to the Google Gemini language model.
- Generates answers based on the available document information.
- Includes page and chunk references.
- Returns a predefined response when the report does not contain relevant information.

**6. Streamlit User Interface**
- Provides an interactive chat interface.
- Maintains conversation history.
- Allows users to configure retrieval settings.
- Displays retrieved source passages for answer verification.

### 📂 Project Structure

```text
invest_telangana_rag/
│
├── data/
│   └── (PDF files and FAISS index)
│
├── src/
│   ├── __init__.py
│   ├── config.py
│   ├── ingestion.py
│   └── retriever.py
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

**Module Description**

- `config.py` – Manages environment variables, API configurations, model settings, and retrieval parameters.
- `ingestion.py` – Handles PDF downloading, document extraction, fixed-size chunking, and FAISS index creation.
- `retriever.py` – Implements hybrid retrieval, Reciprocal Rank Fusion, and the LangChain RAG pipeline.
- `app.py` – Contains the Streamlit interface, sidebar configurations, and interactive chat functionality.
- `data/` – Stores downloaded documents and locally generated vector index files.

### ⚙️ Installation and Execution

Follow these steps to run the project on your local machine.

**Step 1: Clone the Repository**

```bash
git clone https://github.com/sardenaanjali/invest-telangana-rag-assistant.git
cd invest-telangana-rag-assistant
```

**Step 2: Create a Virtual Environment**

```bash
python -m venv venv
```

Activate the environment using PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

If script execution is restricted, run:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

**Step 3: Install Required Packages**

```bash
pip install -r requirements.txt
```

**Step 4: Configure Environment Variables**

Create a `.env` file from the provided template:

```powershell
Copy-Item .env.example .env
```

Open the `.env` file and configure the following:

```env
GOOGLE_API_KEY=your_actual_gemini_api_key

PDF_URL=https://raw.githubusercontent.com/list-tuple/Dec2026_Internship/main/Invest%20Telangana%20Global%20Summit%202026%20Report.pdf
```

Replace the placeholder API key with your valid Google Gemini API key.

**Step 5: Start the Application**

```bash
streamlit run app.py
```

The application will be available at:

`http://localhost:8501`

**Step 6: Build the Knowledge Base**

1. Open the application in your browser.
2. Verify the Google API key in the sidebar.
3. Upload the Summit PDF or use the configured automatic download option.
4. Configure chunk size, overlap, and retrieval weights if required.
5. Click **Build / Rebuild Index**.
6. Wait until the indexing process completes successfully.
7. Enter questions in the chat interface to retrieve information from the report.
8. Expand the source section to examine retrieved passages and page references.

### 🧠 Models and Retrieval Configuration

| Component | Configuration |
|---|---|
| Embedding Model | `models/gemini-embedding-001` |
| Chat Model | `gemini-3.8-flash` |
| Vector Database | FAISS |
| Sparse Retriever | BM25Retriever |
| Fusion Technique | Reciprocal Rank Fusion |
| RRF Constant | 60 |
| Chunk Size | 1000 |
| Chunk Overlap | 150 |
| Dense Retrieval Count | 4 |
| Sparse Retrieval Count | 4 |
| Retrieval Weights | 0.6 / 0.4 |

### 🧪 Sample Questions for Testing

Try the following queries to evaluate the application's retrieval and response generation capabilities:

**Keyword-Based Retrieval**
- What incentives are provided for Electronics and Semiconductor manufacturing?

**Semantic Search**
- Explain the major investment priorities mentioned in the executive brief.

**Hybrid Search**
- What are the differences between the support provided for Data Centers and Electronics manufacturing?

**Document-Based Information**
- What are the major opportunities highlighted in the Telangana Global Summit report?

**Out-of-Scope Question**
- What was the total GDP of Japan in 2024?

*Expected Result:* The system should indicate that the requested information is not available in the reference report.

### 🔐 Security and Reliability

- Stores sensitive API credentials in environment variables.
- Uses password-protected API key input in the Streamlit sidebar.
- Restricts automatic PDF downloads to HTTPS URLs.
- Validates downloaded files before processing.
- Excludes virtual environments, API secrets, and generated artifacts through `.gitignore`.
- Includes error handling for document loading, embedding generation, indexing, retrieval, and response generation.
- Uses document-grounded generation to reduce unsupported answers.

### 📊 Project Highlights

- Implementation of an end-to-end Retrieval-Augmented Generation workflow.
- Integration of dense and sparse information retrieval techniques.
- Improved retrieval through Reciprocal Rank Fusion.
- Modular and maintainable Python project architecture.
- Interactive document-based question answering using Streamlit.
- Context-aware answers with source and page-level references.
- Configurable document processing and retrieval parameters.

### 👩‍💻 Developed By

** Revanth **

*Hybrid Retrieval-Augmented Generation Assistant – Invest Telangana Global Summit 2026*

---

**Project Objective:** To make large PDF reports easier to explore by combining intelligent document processing, hybrid information retrieval, and generative AI into a single interactive application.
