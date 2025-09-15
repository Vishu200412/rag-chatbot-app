# RAG Chatbot with Streamlit and FastAPI

This project is a full-stack Retrieval-Augmented Generation (RAG) chatbot designed to answer questions based on your uploaded documents. It's built with a Streamlit frontend for the user interface and a FastAPI backend for processing documents and handling chat logic.

## 🚀 Features

- **Document Upload**: Upload PDF, DOCX, and HTML files.
- **Vector Indexing**: Automatically processes and indexes documents using **Sentence Transformers** embeddings.
- **Persistent Storage**: The document chunks and their embeddings are stored in a local **ChromaDB** vector store, so your data persists even after the application restarts.
- **Chat Interface**: Interact with the chatbot via a clean, intuitive Streamlit UI.
- **RAG Chain**: The core logic uses a RAG chain to fetch relevant document snippets and pass them to the **Gemini-Flash** model to generate accurate answers.
- **File Management**: View a list of all indexed documents and delete them from the vector store and the database.

## ⚙️ How It Works

1. A user uploads a document through the Streamlit frontend.
2. The Streamlit app sends the file to the FastAPI backend's `/upload-doc` endpoint.
3. The backend processes the file, splits it into chunks, and uses a **Sentence Transformer** model to create embeddings.
4. These embeddings are stored in a ChromaDB vector store.
5. When a user asks a question via the `/chat` endpoint, the backend's RAG chain performs a similarity search on the ChromaDB vector store.
6. The most relevant document chunks are retrieved and passed to the **Gemini-Flash** model along with the user's question, allowing it to generate a contextually-aware response.

## 🛠️ Project Structure

This project is organized into two main folders for clarity and easier deployment.

```
/rag-chatbot-app
├── api/
│   ├── main.py           # FastAPI backend
│   ├── pydantic_models.py
│   ├── langchain_utils.py
│   ├── db_utils.py       
│   ├── chroma_utils.py
│   └── .env
├── app/
│   ├── streamlit_app.py           # Streamlit frontend
│   └── ...
├── requirements.txt
└── .gitignore
```

## 📝 Prerequisites

Before you begin, ensure you have the following installed:
- Python 3.8+
- Git

## 💻 Local Installation and Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: `venv\Scripts\activate`
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up your environment variables:**
   - Create a `.env` file in the `api` directory.
   - Add your API key for the Gemini model:
   ```env
   GOOGLE_API_KEY="your_google_api_key_here"
   ```

## 🚀 Running the Application

To run the full application, you need to start both the backend and frontend in separate terminals.

1. **Start the Backend (in Terminal 1):** Navigate to the `api` folder and run the FastAPI server.
   ```bash
   cd api
   uvicorn main:app --reload
   ```
   
   The backend will be live at `http://localhost:8000`.

2. **Start the Frontend (in Terminal 2):** Navigate to the `app` folder and run the Streamlit app.
   ```bash
   cd app
   streamlit run streamlit_app.py
   ```
   
   Your web browser will open a new tab with the Streamlit chatbot interface.
