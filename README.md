PDF-Based RAG Chatbot for Cybersecurity Professionals
 AI/ML Engineer  ·  github.com/buildsbyhamza
Project Type	Agentic RAG Chatbot — End-to-End Build
Stack	Python · Streamlit · ChromaDB · FAISS · LLM API · Embeddings
Domain	Cybersecurity / Compliance Automation
Status	Complete — available on GitHub
Role	Sole Developer (Architecture, Backend, UI, Deployment)

1. The Problem This Project Solves
Cybersecurity professionals — penetration testers, compliance officers, SOC analysts — spend a disproportionate amount of time searching through dense technical documentation. A typical CVE database entry, security policy binder, or NIST compliance framework can run hundreds of pages. Finding a specific clause, vulnerability detail, or remediation step means either knowing the document cold or running repeated keyword searches that often surface the wrong section entirely.
The real cost is not just time — it is context collapse. A security analyst mid-incident cannot afford to tab through a 300-page PDF to find the one paragraph that describes the affected system's configuration requirements. I built this chatbot to solve exactly that: give security professionals a natural language interface to their own documentation, so that asking "What does our policy say about third-party access to production systems?" returns a precise, sourced answer in seconds instead of minutes.

2. Architecture and Tools Used
The system is built on a Retrieval-Augmented Generation (RAG) architecture, which means the LLM does not "know" the documents — it reads relevant passages retrieved on-demand before generating a response. This is a deliberate design choice: it keeps the system accurate, auditable, and updatable without any fine-tuning.

Document Ingestion Layer: PDF documents are loaded and split into overlapping text chunks using a custom chunking strategy tuned for technical documents (longer chunks with overlap to preserve context across section boundaries).
Embedding Pipeline: Each chunk is converted into a dense vector representation using a sentence embedding model. I evaluated multiple embedding models on cybersecurity-specific text and selected the one with the strongest semantic separation on domain vocabulary.
Vector Database: Embeddings are stored and indexed in ChromaDB (primary) with FAISS as an alternative backend for performance benchmarking. Retrieval is done via cosine similarity search — the top-k most semantically relevant chunks are fetched per query.
LLM Response Layer: Retrieved chunks are injected into a carefully engineered prompt alongside the user's question. The LLM is instructed to answer only from the provided context and to flag when it cannot find a reliable answer — a critical requirement for compliance use cases where hallucinated policy references are dangerous.
Frontend: A Streamlit application provides the user interface — a clean chat window where users can upload PDFs, ask questions, and see responses with source references highlighted.
