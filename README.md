# LangChain RAG & Agents Experiments

This repository contains Jupyter Notebooks exploring advanced LangChain concepts, primarily focusing on Retrieval-Augmented Generation (RAG) and AI Agent implementations.

## Project Structure

- `jupyter/new_rag.ipynb`: An interactive notebook demonstrating how to build a RAG pipeline and an AI agent using LangChain, OpenAI embeddings (`text-embedding-3-large`), and a vector store. It covers topics like prompt contexts and task decomposition.
- `jupyter/sql_agent.ipynb`: A practical demonstration of building a LangChain SQL agent to interact with a sample SQLite database (`Chinook.db`).
- `requirements.txt`: Project dependencies including LangChain, OpenAI, Jupyter, and other relevant tools.

## Requirements

Ensure you have Python installed. The project dependencies are tracked in `requirements.txt` and primarily include:

- LangChain ecosystem (`langchain`, `langchain-core`, `langchain-openai`, `langchain-community`)
- LangGraph (`langgraph`)
- Jupyter Notebook environment
- OpenAI Python wrapper

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd RAG
   ```

2. **Create a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Variables:**
   The notebooks rely on `.env` files or manual inputs for your API keys. Make sure to have the following available:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   LANGSMITH_API_KEY=your_langsmith_api_key_here  # Optional for tracing
   LANGSMITH_TRACING=true
   ```

## Usage

1. Start the Jupyter Notebook server:
   ```bash
   jupyter notebook
   ```

2. Open the notebooks in the `jupyter/` directory and execute the cells at your own pace.
