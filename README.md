# Multi-PDF Conversational Chatbot 

A Streamlit-based application that enables users to interact with multiple PDF documents through natural language conversations. The project combines document retrieval, vector embeddings, and Large Language Models (LLMs) to provide context-aware answers from uploaded PDFs.

## Project Description

This application allows users to upload one or more PDF files and ask questions related to their content. The system extracts text from the uploaded documents, divides it into manageable chunks, converts them into embeddings, and stores them in a FAISS vector database for efficient retrieval.

When a user submits a query, the chatbot retrieves the most relevant document sections and generates responses using a conversational language model while maintaining chat history for context-aware interaction.


## Features

- **Multiple PDF Support:** Upload and process several PDF files simultaneously.
- **PDF Text Extraction:** Reads and extracts textual content from uploaded documents.
- **Text Chunking:** Splits large text into smaller overlapping chunks for efficient retrieval.
- **Vector Embeddings:** Generates semantic embeddings using HuggingFace Instructor models.
- **FAISS Vector Store:** Stores embeddings for fast similarity-based document retrieval.
- **Conversational Memory:** Preserves previous interactions using conversation memory.
- **Interactive Chat Interface:** Built with Streamlit for a simple and user-friendly experience.
- **Context-Aware Responses:** Retrieves relevant document content before generating answers.


## Workflow

1. Upload PDF documents through the Streamlit interface.
2. Extract text from all uploaded files.
3. Split the extracted text into overlapping chunks.
4. Generate embeddings for each chunk.
5. Store embeddings in a FAISS vector database.
6. Ask questions related to the uploaded PDFs.
7. Retrieve relevant chunks and generate conversational responses.


## Technologies and Libraries

- **Python 3**
- **Streamlit** — frontend interface for the chatbot
- **LangChain** — conversational retrieval pipeline and memory handling
- **PyPDF2** — PDF text extraction
- **FAISS** — vector similarity search
- **HuggingFace Transformers** — language model integration
- **HuggingFace Instructor Embeddings** — semantic embedding generation
- **TensorFlow / Transformers Ecosystem**
- **dotenv** — environment variable management


## Models Used

### Embedding Model
- `hkunlp/instructor-xl`

### Language Model
- `google/flan-t5-base`

## Core Functionalities

### `get_pdf_text()`
Extracts text content from uploaded PDF files.

### `get_text_chunks()`
Divides extracted text into overlapping chunks for better retrieval performance.

### `get_vectorstore()`
Creates embeddings from text chunks and stores them in a FAISS vector database.

### `get_conversation_chain()`
Builds a conversational retrieval pipeline with memory support.

### `handle_userinput()`
Processes user queries and displays chat history in the interface.


## Application Interface

The application includes:

- A sidebar for uploading and processing PDFs
- A text input field for asking questions
- Chat-style interaction between the user and the AI assistant
- Persistent conversation history during the session


## Running the Project

Install the required dependencies and start the Streamlit application:

```bash
streamlit run app.py