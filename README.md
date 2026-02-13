# RAG Chatbot


An automated Retrieval-Augmented Generation (RAG) pipeline built with n8n that ingests documents from Google Drive, generates vector embeddings, and provides an intelligent chatbot capable of answering questions grounded in your own data.

## Why RAG?

Large language models are powerful, but they can only draw on the data they were trained on. RAG solves this by retrieving relevant context from your own documents at query time and injecting it into the prompt. The result is an AI assistant that gives accurate, source-grounded answers specific to your knowledge base — without fine-tuning a model.

## Architecture

The workflow consists of two independent pipelines that share a common Pinecone vector store.

<div align="center">
  <img src="assets/architecture.png" alt="RAG Chatbot Architecture — Ingestion and Chat pipelines" width="100%" />
</div>

### Pipeline 1 — Document Ingestion

| Step | Node | Purpose |
|------|------|---------|
| 1 | **Google Drive Trigger** | Polls a designated Google Drive folder every minute for new or updated files |
| 2 | **Download File** | Downloads the detected file as binary data |
| 3 | **Recursive Character Text Splitter** | Splits the document into manageable, overlapping chunks to preserve context across boundaries |
| 4 | **Default Data Loader** | Loads the binary file content and passes chunks to the vector store |
| 5 | **OpenAI Embeddings** | Converts each text chunk into a high-dimensional vector using OpenAI's embedding model |
| 6 | **Pinecone Vector Store** | Stores the resulting vectors in a Pinecone index for fast similarity search |

### Pipeline 2 — Chat Interface

| Step | Node | Purpose |
|------|------|---------|
| 1 | **Chat Trigger** | Exposes a chat interface that accepts user messages |
| 2 | **AI Agent** | Orchestrates the conversation — decides when to call tools, formulates responses |
| 3 | **OpenAI Chat Model (GPT-4.1-mini)** | Serves as the agent's language model for reasoning and response generation |
| 4 | **Simple Memory** | Maintains a sliding buffer window of recent messages for multi-turn conversations |
| 5 | **Vector Store Tool** | Retrieves semantically relevant document chunks from Pinecone to ground the agent's answers |

## Technology Stack

| Technology | Role | Why It Was Chosen |
|-----------|------|-------------------|
| **n8n** | Workflow automation | Open-source, visual workflow builder with native LangChain AI nodes — enables rapid prototyping of AI pipelines without writing backend code |
| **OpenAI GPT-4.1-mini** | Language model | Strong reasoning capability at a lower cost and latency compared to full GPT-4, well-suited for conversational RAG |
| **OpenAI Embeddings** | Text vectorization | Industry-standard embedding model that produces high-quality semantic representations for similarity search |
| **Pinecone** | Vector database | Fully managed, low-latency vector store purpose-built for production similarity search at scale |
| **Google Drive** | Document source | Widely used cloud storage — the trigger enables a hands-off ingestion workflow where uploading a file is all it takes |
| **LangChain (via n8n)** | AI orchestration | Provides the agent, memory, and tool abstractions that connect the LLM to the vector store |

## Prerequisites

- [n8n](https://n8n.io) instance (self-hosted or cloud)
- [OpenAI API key](https://platform.openai.com/api-keys)
- [Pinecone account](https://www.pinecone.io) with an index created
- [Google Cloud project](https://console.cloud.google.com) with the Google Drive API enabled and OAuth credentials configured

## Setup

1. **Import the workflow**
   - Open your n8n instance
   - Go to **Workflows** and click **Import from File**
   - Select `RAG embedding and chat.json`

2. **Configure credentials**
   - **OpenAI** — Add your API key under *Credentials > OpenAI API*
   - **Pinecone** — Add your API key and environment under *Credentials > Pinecone API*
   - **Google Drive** — Connect your Google account via OAuth2

3. **Set the Google Drive folder**
   - Open the **Google Drive Trigger** node
   - Select the folder you want to monitor for new documents

4. **Set the Pinecone index**
   - Open both **Pinecone Vector Store** nodes (ingestion and chat)
   - Select the same Pinecone index in each

5. **Activate the workflow**
   - Toggle the workflow to **Active**
   - The ingestion pipeline will begin polling Google Drive automatically

## Usage

### Ingesting Documents
Upload any supported file (PDF, DOCX, TXT, etc.) to the configured Google Drive folder. The workflow will automatically detect the file, chunk it, generate embeddings, and store them in Pinecone within minutes.

### Chatting
Open the n8n chat interface (accessible via the **Chat Trigger** node's test URL or embedded in your application). Ask questions about your documents — the agent will retrieve relevant context from the vector store and provide grounded, conversational answers with memory of the current session.



## Author

**Aaron**
