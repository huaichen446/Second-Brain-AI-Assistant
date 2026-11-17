# Second Brain AI Assistant

A **demo AI assistant** that answers questions using information retrieved from personal notes and documents. It uses Retrieval-Augmented Generation (RAG) to bring relevant context into LLM responses.

> **Demo / proof of concept.** Built for experimenting with RAG and AI agents, not for production use.

## What it does

- Loads and processes Notion notes or a sample dataset.
- Stores document content and vector embeddings in MongoDB.
- Retrieves relevant passages and generates answers with an LLM.
- Runs an agent with a simple Gradio chat interface.
- Includes optional evaluation tools for checking LLM responses.

**Tech stack:** Python, LangChain, MongoDB, ZenML, OpenAI API, Docker, Gradio, Hugging Face, Opik.

## Run locally

You will need **Git, Docker (with Docker Compose), Make, and [uv](https://docs.astral.sh/uv/)**. Start Docker before running the commands below.

This project uses Python **3.12.8** for the data pipeline and **3.11.11** for the chat app.

### 1. Clone the repository

```bash
git clone https://github.com/huaichen446/Second-Brain-AI-Assistant.git
cd Second-Brain-AI-Assistant
uv python install 3.12.8 3.11.11
```

### 2. Prepare the data and RAG index

```bash
cd apps/second-brain-offline
uv sync
cp .env.example .env
```

Open `apps/second-brain-offline/.env` and add your API credentials.

Set `OPENAI_API_KEY` for the OpenAI-based RAG pipeline. Other settings such as `HUGGINGFACE_ACCESS_TOKEN` and `COMET_API_KEY` are used for additional model and evaluation features.

Then run:

```bash
make download-notion-dataset
make local-infrastructure-up
make etl-pipeline
make compute-rag-vector-index-openai-parent-pipeline
```

These commands download the sample Notion data, start MongoDB and the local ZenML environment, process the documents, and create the vector index.

### 3. Launch the AI assistant

From the `second-brain-offline` directory:

```bash
cd ../second-brain-online
uv sync
cp .env.example .env
```

Open `apps/second-brain-online/.env` and set your API credentials (at least `OPENAI_API_KEY` for the OpenAI workflow).

Keep the same RAG retriever configuration that you used when building the index.

Launch the chat interface:

```bash
make run_agent_app RETRIEVER_CONFIG=configs/compute_rag_vector_index_openai_parent.yaml
```

Open the **local Gradio URL shown in the terminal** to try the demo.

### Optional: test a query from the terminal

From `apps/second-brain-online`:

```bash
make run_agent_query RETRIEVER_CONFIG=configs/compute_rag_vector_index_openai_parent.yaml
```

## Project layout

```text
apps/
├── second-brain-offline/   # Data processing and RAG indexing
├── second-brain-online/    # Agent and Gradio interface
└── infrastructure/        # Docker services
```

**Notes:** An internet connection and valid API credentials are needed for the external LLM services. API usage may incur costs. Run the offline indexing steps before starting the chat app. On Windows, use WSL for the shell commands above.
