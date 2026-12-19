# atlas-enterprise-ai-production-ready-rag
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

fastapi==0.115.12 - FastAPI is a modern Python framework used to build APIs. It allows the frontend and other applications to communicate with our Python backend and access its functionalities through HTTP requests and responses.

uvicorn[standard]==0.34.2 - Uvicorn is a web server that runs our FastAPI application and handles incoming HTTP requests and sends responses back to clients.

jinja2==3.1.6 - Jinja2 is a Python templating engine used to dynamically generate HTML pages by combining HTML templates with Python data. 

pydantic-settings==2.8.1 - Pydantic Settings is a Python library used to manage application configuration and environment variables, usually loaded from a .env file.


boto3==1.37.38 - Boto3 is the AWS SDK for Python. It allows Python applications to communicate with and interact with AWS services programmatically.

psycopg[binary,pool]==3.2.6 - Psycopg is a Python PostgreSQL adapter used to connect Python applications to PostgreSQL databases and execute SQL queries

pypdf==5.4.0 - pypdf is a Python library used to read, extract text, split, merge and manipulate PDF files programmatically.

python-docx==1.1.2 - python-docx is a Python library used to create, read, modify and manipulate Microsoft Word (.docx) documents programmatically.

httpx==0.28.1 - HTTPX is a Python HTTP client library used to send HTTP requests and receive responses from external APIs and web servers.

langgraph>=0.2,<2 - LangGraph is a framework used to build stateful, multi-step AI agent workflows. It allows multiple agents or components to communicate, make decisions and execute tasks in a structured way.

pinecone>=5,<9 - Pinecone is a cloud-based vector database used to store and search high-dimensional vector embeddings efficiently. It is commonly used in RAG applications for semantic search.

python-dotenv==1.0.1 - python-dotenv is a Python library used to load environment variables from a .env file into a Python application.

# Agent observability (optional at runtime)
glassflow-rius>=1.0,<2.0 - GlassFlow RIUS is a Python library used for observability and monitoring in AI/data workflows. It integrates with OpenTelemetry to collect and export telemetry data, helping developers monitor application behaviour. 

# 🏗️ System Architecture – Atlas Enterprise AI (Production-Ready RAG)

## 1. Architecture Overview

Atlas Enterprise AI is a production-ready, multi-tenant RAG (Retrieval-Augmented Generation) application that enables employees and clients to upload documents, interact with them using AI, retrieve relevant information, and manage sensitive operations through Human-in-the-Loop (HITL) approval workflows.

The system uses **FastAPI, LangGraph, Amazon S3, Pinecone, PostgreSQL, Amazon Bedrock, and GlassFlow RIUS** to provide document processing, AI-powered retrieval, workflow orchestration, security guardrails, and observability.

## 2. Architecture Components

### 1. Users – Frontend
The frontend provides a web interface for employees and clients (per tenant) to interact with the application.

**Features:**
- Chat with documents using RAG and Agentic AI.
- Upload documents (PDF, TXT, etc.).
- View uploaded and processed documents.
- Submit requests for approval.
- View application metrics and logs through an admin dashboard.

**Technologies:** HTML, CSS, JavaScript, React (as indicated in the architecture).

### 2. Backend – FastAPI
FastAPI acts as the backend layer and exposes REST APIs to connect the frontend with the AI application.

**API Endpoints:**
- `/api/chat` – Handles user questions and document-based conversations.
- `/api/upload-url` – Generates presigned URLs for document uploads.
- `/api/ingest` – Triggers document ingestion.
- `/api/documents` – Retrieves document information and processing status.
- `/api/approvals` – Handles approval-related requests.
- `/api/metrics` – Provides application metrics.

### 3. Application Core – LangGraph Agent Workflow
This is the central intelligence layer of the application. LangGraph orchestrates the AI workflow, coordinates tools, maintains state, and controls execution.

**A. Input Guardrails**
- Prompt injection detection.
- Sensitive query blocking.
- Personally Identifiable Information (PII) detection.
- Human-in-the-Loop action detection.

**B. LangGraph Agent Workflow**
- Query understanding.
- RAG (Retrieval-Augmented Generation).
- Tool usage.
- Memory management using PostgreSQL.
- Human-in-the-Loop decision flow.
- Structured output generation.

**C. Tools & Integrations**
- Document retrieval.
- Amazon Bedrock LLM integration.
- Vector search using Pinecone.
- Database queries.
- External tools (if required).

**D. Output Guardrails**
- Sensitive information filtering.
- Prevention of API key leakage.
- Hallucination control.
- Response validation.
- Citation and reference validation.
- Tenant-specific rules.

**E. Response Generation**
- Generates grounded answers with citations.
- Produces safe and formatted responses.
- Returns user-friendly output.

### 4. File Storage – Amazon S3
Amazon S3 is used to store original documents uploaded by users.

**Responsibilities:**
- Store original documents.
- Support browser-direct uploads using presigned URLs.
- Provide secure and scalable file storage.
- Use server-side encryption (SSE).

### 5. Ingestion Worker – `worker/ingest.py`
The ingestion worker processes uploaded documents in the background.

**Responsibilities:**
1. Download files from Amazon S3.
2. Extract text from PDF, TXT, and other supported formats.
3. Split extracted text into smaller chunks.
4. Generate embeddings using Amazon Bedrock Titan Embeddings.
5. Store embeddings in Pinecone.
6. Update document processing status in PostgreSQL.
7. Track ingestion activity using GlassFlow RIUS.

### 6. Vector Database – Pinecone
Pinecone stores document embeddings and supports semantic similarity search.

**Responsibilities:**
- Store document embeddings.
- Perform semantic similarity searches.
- Retrieve relevant document chunks.
- Provide fast and scalable vector retrieval.
- Support automatic index creation.

### 7. Relational Database – PostgreSQL (on Render)
PostgreSQL stores structured application data, conversation history, approval information, and audit records.

**Database tables:**
- `documents` – Document metadata.
- `chat_history` – Conversation memory.
- `approvals` – Human-in-the-Loop approval requests.
- `feedback` – User feedback.
- `audit_events` – Audit logs.
- `guardrail_logs` – Blocked events and guardrail activity.

### 8. Amazon Bedrock – LLMs & Embeddings
Amazon Bedrock provides access to foundation models for AI-powered document processing and response generation.

**Models and services shown:**
- Claude / Nova / Titan – LLMs for chat and response generation.
- Titan Embeddings – Generates vector embeddings for document chunks.
- Other Bedrock models – Available for additional requirements.

### 9. Observability – GlassFlow RIUS
GlassFlow RIUS provides observability and monitoring capabilities across the application.

**Responsibilities:**
- Trace LangGraph workflows.
- Monitor LLM calls.
- Track document ingestion.
- Collect real-time logs and metrics.
- Support error detection and debugging.
- Integrate with OpenTelemetry.
- Apply privacy controls.
- Track latency and token usage.

### 10. Human-in-the-Loop (HITL)
The Human-in-the-Loop layer allows sensitive operations to be reviewed and approved by administrators before execution.

**Workflow:**
1. Detect a sensitive request.
2. Create an approval request.
3. Send the request for admin review.
4. Admin reviews and approves or rejects the request.
5. Update the request status.
6. Record the decision in the audit log.

This provides additional control over sensitive operations and ensures that important actions are not executed without the required human approval.

---

## 3. End-to-End Data Flow

### Document Ingestion Flow

1. User uploads a document through the frontend.
2. FastAPI generates a presigned S3 upload URL.
3. The browser uploads the document directly to Amazon S3.
4. FastAPI triggers the ingestion worker.
5. The ingestion worker downloads the document from S3.
6. Text is extracted and divided into smaller chunks.
7. Amazon Bedrock Titan generates embeddings.
8. Embeddings are stored in Pinecone.
9. Document metadata and processing status are updated in PostgreSQL.
10. GlassFlow RIUS tracks ingestion activity.

### RAG Chat Flow

1. User submits a question through the frontend.
2. FastAPI receives the request through `/api/chat`.
3. Input guardrails inspect the query for malicious or sensitive content.
4. LangGraph orchestrates the AI workflow.
5. The query is converted into an embedding.
6. Pinecone retrieves relevant document chunks.
7. Retrieved context is passed to the Amazon Bedrock LLM.
8. The LLM generates a context-grounded response.
9. Output guardrails validate the response and citations.
10. The final response is returned to the frontend.
11. Conversation history is maintained in PostgreSQL.
12. GlassFlow RIUS collects workflow traces and monitoring information.

### Human-in-the-Loop Flow

1. A sensitive operation is detected.
2. An approval request is created.
3. The request is stored in PostgreSQL.
4. An administrator reviews the request.
5. The administrator approves or rejects the operation.
6. The application updates the approval status.
7. The decision is recorded in the audit log.

---

## 4. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | HTML, CSS, JavaScript / React | User interface |
| Backend | FastAPI | REST API development |
| API Server | Uvicorn | Runs the backend |
| Agent Orchestration | LangGraph | Stateful AI workflows |
| LLM | Amazon Bedrock | AI response generation |
| Embeddings | Amazon Titan Embeddings | Text vectorization |
| Vector Database | Pinecone | Semantic search |
| Relational Database | PostgreSQL | Structured data and memory |
| File Storage | Amazon S3 | Document storage |
| Document Processing | pypdf, python-docx | PDF and DOCX extraction |
| Configuration | Pydantic Settings, python-dotenv | Environment management |
| Database Connectivity | Psycopg | PostgreSQL connection |
| Observability | GlassFlow RIUS, OpenTelemetry | Tracing and monitoring |
| Containerization | Docker | Application containerization |
| Version Control | Git, GitHub | Source code management |
| CI/CD | GitHub Actions | Automated integration and deployment |

---

## 5. Architecture Summary

The Atlas Enterprise AI architecture follows a modular design in which FastAPI handles incoming requests, LangGraph orchestrates AI workflows, Amazon S3 stores original documents, the ingestion worker processes documents, Pinecone enables semantic retrieval, PostgreSQL manages structured application data, and Amazon Bedrock provides LLM and embedding capabilities.

Input and output guardrails provide security controls, while Human-in-the-Loop workflows introduce administrator approval for sensitive operations. GlassFlow RIUS provides observability across the application.

Together, these components form a scalable, secure, and observable enterprise RAG and Agentic AI system.


## Implementation Steps

The project is divided into four phases to ensure a structured development process.

- **Phase 1 — Infrastructure:** Set up the environment, PostgreSQL, AWS services, and Pinecone vector database.
- **Phase 2 — AI Engineering:** Implement RAG, memory management, guardrails, observability, Human-in-the-Loop (HITL), and LangGraph workflows.
- **Phase 3 — Full-Stack Application:** Develop the backend APIs and frontend using HTML, CSS, and JavaScript.
- **Phase 4 — Integration and Testing:** Configure S3 CORS, perform testing, prepare documentation, and demonstrate the complete end-to-end application.






