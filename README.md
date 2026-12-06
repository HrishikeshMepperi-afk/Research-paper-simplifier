# Research Paper Simplifier

A Streamlit application that helps users understand complex research papers. Upload a PDF, and the app extracts its text, indexes it for semantic search, and uses Groq-powered Retrieval-Augmented Generation (RAG) to answer questions in clear, accessible language.

## Features

- Upload research papers as PDF documents
- Automatically extract and split text into searchable chunks
- Find relevant passages with FAISS and Hugging Face embeddings
- Ask follow-up questions through a conversational interface
- Receive concise explanations grounded in the uploaded document
- Avoid unsupported answers when information is not present in the paper

## How It Works

1. **PDF processing:** `DocumentProcessor` extracts text from each PDF page with PyPDF2.
2. **Chunking:** LangChain's `RecursiveCharacterTextSplitter` divides the text into overlapping chunks.
3. **Embeddings:** `all-MiniLM-L6-v2` converts the chunks into vector embeddings.
4. **Retrieval:** FAISS retrieves the four chunks most relevant to each question.
5. **Answer generation:** Groq's `llama-3.1-8b-instant` model generates a grounded, simplified response.

## Requirements

- Python 3.8 or later
- A [Groq API key](https://console.groq.com/keys)

## Installation

Clone the repository:

```bash
git clone https://github.com/HrishikeshMepperi-afk/dtsr-proj.git
cd dtsr-proj
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows, activate it with:

```bash
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install streamlit langchain langchain-core langchain-community langchain-groq langchain-text-splitters PyPDF2 faiss-cpu sentence-transformers python-dotenv
```

## Configuration

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

The application validates this setting through `config.py` when it starts.

## Running the App

```bash
streamlit run app.py
```

Streamlit will print a local URL, typically `http://localhost:8501`, and open the app in your browser.

## Usage

1. Open the app and use the sidebar document uploader.
2. Upload a PDF research paper.
3. Wait until the document is processed and the success message appears.
4. Enter a question in the chat box, for example:
   - What is the main contribution of this paper?
   - Explain the methodology in simple terms.
   - What datasets were used?
   - Summarize the key findings.
5. Uploading a different PDF resets the chat and creates a new vector index.

## Project Structure

```text
.
├── app.py                 # Streamlit interface and application flow
├── chat_engine.py         # RAG chain and Groq chat model
├── config.py              # Environment variables and model settings
├── document_processor.py  # PDF text extraction and chunking
├── vector_store.py        # Hugging Face embeddings and FAISS retrieval
└── README.md
```

## Configuration Defaults

| Setting | Value |
|---|---|
| Embedding model | `all-MiniLM-L6-v2` |
| Groq model | `llama-3.1-8b-instant` |
| Chunk size | 1000 characters |
| Chunk overlap | 200 characters |
| Retrieved chunks | 4 |
| LLM temperature | 0.3 |

## Limitations

- Answer quality depends on the text extracted from the PDF. Scanned documents may require OCR.
- Responses are based only on the uploaded paper's retrieved context.
- Processing and embedding time increase with document size.
- An active Groq API key and network connection are required.

## License

No license has been specified for this repository. Add one if you intend to permit reuse, modification, or distribution by others.
