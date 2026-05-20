# 🤖 AI-Powered Customer Support Agent (n8n Workflow)

An automated n8n workflow that monitors an incoming Gmail inbox, classifies incoming emails using a localized LLM, and uses a Retrieval-Augmented Generation (RAG) AI Agent powered by Pinecone Vector Store to reply to customer inquiries automatically.

## 🚀 Features

-   **Automated Email Ingestion**: Polls Gmail every minute for unread messages.
-   **Local AI Classification**: Uses `ministral-3:8b` via Ollama to screen and separate customer support tickets from spam/other emails.
-   **RAG-Augmented Responses**: Employs an Advanced AI Agent utilizing a Pinecone Vector database containing your store's specific Policy and FAQ documents.
-   **Auto-Labeling**: Organizes processed support threads in Gmail by assigning them to the `CATEGORY_FORUMS` label automatically.
-   **Brand-Consistent Outputs**: Generates friendly, emoji-rich responses signed off officially by *Mr. Helpful from NEXORA E-COMMERCE STORE*.

## 🛠️ System Architecture & Node Stack

### Triggers & Core Logic
-   **Gmail Trigger**: Configured to poll the inbox continuously.
-   **Text Classifier**: Routes emails conditionally based on intent evaluation.
-   **NoOp (No Operation)**: Safely sinks and drops non-customer queries.

### AI & Embeddings Stack (Ollama + Pinecone)
-   **Ollama Model (`ministral-3:8b`)**: Drives the categorization node.
-   **Ollama Chat Model (`qwen3-vl:235b-instruct`)**: Drives the primary reasoning engine inside the AI Agent.
-   **Ollama Embeddings (`nomic-embed-text:latest`)**: Generates vector strings for real-time semantic search queries.
-   **Pinecone Vector Store**: Connects to index `rag-pipeline-and-chatbot` (Namespace: `FAQ`) to fetch relevant contextual company guidelines.

### Output Actions
-   **Gmail Node (Add Label)**: Moves the resolved email thread for tracking.
-   **Gmail Node (Reply)**: Sends the generated payload directly back to the customer.

## 📋 Prerequisites

Before importing this workflow, ensure you have set up the following accounts and credentials:

1.  **n8n Instance**: An active self-hosted or cloud-based n8n instance.
2.  **Google Cloud Console OAuth2**: Credentials configured with Gmail access scopes (`gmail.labels`, `gmail.send`, `gmail.modify`).
3.  **Ollama Instance**: Running locally or on a cloud server with the following models pre-pulled:
    ```bash
    ollama pull ministral-3:8b
    ollama pull qwen3-vl:235b-instruct
    ollama pull nomic-embed-text:latest
    ```
4.  **Pinecone Account**: An active vector database index named `rag-pipeline-and-chatbot` containing an updated namespace named `FAQ`.

## 📦 Installation & Setup

1.  **Copy the Workflow JSON**: Copy the entire contents of the workflow JSON file from this repository.
2.  **Import to n8n**: Open your n8n workspace, click on the **Workflows** menu, select **Import from File/URL**, or simply press `Ctrl + V` (`Cmd + V` on Mac) directly on the blank canvas.
3.  **Configure Credentials**:
    *   Open the **Gmail Trigger** and link your `Google-O-Auth-Anas-Customer-Support-Agent` account.
    *   Open the **Ollama** nodes and update the base URL to match your local or remote instance network configuration.
    *   Open the **Pinecone Vector Store** node and provide your unique API key.
4.  **Activate Workflow**: Toggle the workflow state from **Inactive** to **Active** in the top-right corner of your n8n canvas.

## ⚙️ Prompt Configuration Detail

The system instructions running inside the **AI Agent** node enforce strict behavior guidelines:

```text
# Overview
You are a customer support agent, your job is to respond to incoming emails with relevant information using your KnowledgeBase tool.

## Instructions
- Your output should be friendly and use emojis.
- Sign off as Mr. Helpful from NEXORA E-COMMERCE STORE.

## Output
- Output only the body content of the email
```

## 🤝 License

This project is open-source software licensed under the MIT License.
