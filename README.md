# 📚 Multi-Format RAG Document Analyzer

An intelligent document assistant capable of processing multiple file formats (PDF, DOCX, TXT, CSV) using Retrieval-Augmented Generation (RAG). This project leverages **LangChain**, **OpenAI**, and **ChromaDB** to provide a seamless chat interface for document analysis.

## 🚀 Features

-   **Multi-Format Support**: Easily upload and analyze `.pdf`, `.docx`, `.txt`, and `.csv` files.
-   **Local Vector Storage**: Uses **ChromaDB** to store document embeddings locally, ensuring fast retrieval.
-   **Intelligent RAG Pipeline**: Combines **LangChain** with **OpenAI’s GPT-3.5-turbo** and `text-embedding-3-small` models for precise, context-aware answers.
-   **Interactive UI**: A sleek **Gradio** web interface for document uploading and conversational analysis.
-   **Context-Strict Answers**: The assistant is instructed to answer strictly based on the provided document content, ensuring high accuracy.

## 🛠️ Tech Stack

-   **Core Framework**: [LangChain](https://python.langchain.com/)
-   **LLM & Embeddings**: [OpenAI GPT-3.5-turbo & text-embedding-3-small](https://openai.com/)
-   **Vector Database**: [ChromaDB](https://www.trychroma.com/)
-   **User Interface**: [Gradio](https://gradio.app/)
-   **Document Loaders**: `pypdf`, `docx2txt`, `CSVLoader`

## 📋 Prerequisites

-   Python 3.8+
-   An **OpenAI API Key** with sufficient credits.

## ⚙️ Installation & Setup

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```

2.  **Install Dependencies**:
    ```bash
    pip install -qU langchain langchain-openai langchain-chroma chromadb pypdf tiktoken gradio docx2txt langchain-community pysqlite3-binary
    ```

3.  **Environment Variables**:
    Ensure your `OPENAI_API_KEY` is set in your environment or provided via the notebook interface.

## 📖 Usage

### Running in Google Colab
1.  Open the `rag_operation.ipynb` notebook in Colab.
2.  Install the required packages in the first cell.
3.  Add your OpenAI API key to the Colab secrets/userdata.
4.  Run the RAG Pipeline and UI cell.
5.  Use the Gradio interface to upload and chat with your documents.

### Local Execution
1.  Ensure all dependencies are installed.
2.  Run the notebook or export it to a Python script.
3.  Launch the Gradio app and navigate to the provided local URL (usually `http://127.0.0.1:7860`).

## ⚠️ Troubleshooting & Notes

-   **Quota Exceeded**: If you see a `RateLimitError: 429`, please check your OpenAI billing details. RAG operations require a small amount of credits for embeddings and chat generation.
-   **Unsupported Files**: Ensure your file extensions are exactly `.pdf`, `.docx`, `.txt`, or `.csv`.

## 🔮 Future Enhancements

-   Support for more complex document layouts (tables, images).
-   Integration with open-source LLMs (e.g., Llama 3) via Ollama.
-   Persistent database storage for multi-session document analysis.

---

*Developed as part of the Saxiflex Intern program - Week 6.*
