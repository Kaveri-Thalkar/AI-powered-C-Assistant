C++ Q&A (RAG with Ollama + Gemma 2B)

A simple Retrieval-Augmented Generation (RAG) app that answers C++ questions from a local reference text file. It runs fully offline: embeddings and the LLM both run on your own machine.

Built with Streamlit, LangChain, FAISS, HuggingFace embeddings and Ollama (gemma2:2b).

How it works
Loads cpp_reference_data.txt using TextLoader.
Splits the text into small chunks (size 200, overlap 20).
Embeds the chunks with all-MiniLM-L6-v2 and stores them in a FAISS vector store.
For each question, retrieves the most similar chunks.
Passes those chunks as context to gemma2:2b (via Ollama), which answers using only that context.
If the answer is not in the context, the model says it doesn't know.
Question -> FAISS similarity search -> Top chunks -> Prompt + context -> Gemma 2B -> Answer
Project structure
.
├── app.py                    # Streamlit app
├── cpp_reference_data.txt    # Knowledge base (your C++ reference text)
├── requirements.txt
└── README.md
Prerequisites
Python 3.9+
Ollama installed and running
Setup
Clone the repo
bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
Create a virtual environment (recommended)
bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
Install dependencies
bash
pip install -r requirements.txt
Pull the model with Ollama
bash
ollama pull gemma2:2b
Add your data Make sure cpp_reference_data.txt is in the project folder (UTF-8 text).
Run
bash
streamlit run app.py

Open the URL shown in the terminal (usually http://localhost:8501), type a C++ question, and you'll get an answer along with the retrieved context chunks.

requirements.txt
streamlit
langchain-community
langchain-text-splitters
langchain-huggingface
langchain-ollama
sentence-transformers
faiss-cpu
Configuration

Edit these constants at the top of app.py:

Variable	Default	Description
DATA_FILE	cpp_reference_data.txt	Text file used as knowledge base
MODEL_NAME	gemma2:2b	Ollama model name

Chunking can be tuned in build_db() via chunk_size and chunk_overlap.

Notes
The first run downloads the all-MiniLM-L6-v2 embedding model, so it may take a moment.
Make sure the Ollama service is running before starting the app.
Answer quality depends on your data file and the small 2B model. Try a larger model (e.g. gemma2:9b) for better results.
License

MIT (or whichever license you choose)
