# Architecture Overview

## System Architecture

The Bioethics Project is built on an architecture that seamlessly integrates document processing, semantic search, and text generation capabilities through a sophisticated RAG pipeline. The system is split into frontend and backend components, with a core services layer that handles the complex interactions between document retrieval and text generation.

### Component Interaction
```mermaid
graph LR
    subgraph Frontend[Frontend]
        UI[Streamlit]
    end

    subgraph Backend[Backend]
        API[FastAPI]
    end

    subgraph Services[Core]
        R[Retrieval Service]
        G[Generation Service]
    end

    UI -->|Request| API
    API -->|Search| R
    API -->|Prompt with Retrieval| G
    R -->|Retrieval Chunks| API
    G -->|Generated Answers| API
    API -->|Response| UI

    style Frontend fill:#f0f7ff,stroke:#333,stroke-width:2px
    style Backend fill:#fff0f0,stroke:#333,stroke-width:2px
    style Services fill:#f0fff0,stroke:#333,stroke-width:2px
```

The frontend, built with Streamlit, provides an intuitive user interface for document upload, template selection, and interaction. It communicates with the backend through RESTful APIs, which coordinate the complex interactions between document processing, vector storage, and text generation services.

The backend, implemented using FastAPI, serves as the central orchestrator of the system. It manages the flow of data between the frontend and core services, ensuring efficient document processing, retrieval, and generation.

### Core Services

At the heart of the system lies the core services layer, which implements the RAG pipeline and provides the fundamental functionality for document processing and analysis:

1. **Embedding Service**
   - Powered by HuggingFace models (sentence-transformers/all-MiniLM-L12-v2)
   - Transforms text into vector representations for semantic search
   - Handles document chunking and metadata preservation
   - Manages embedding model configuration and optimization

2. **Retriever Service**
   - Manages the Qdrant vector database operations
   - Implements MMR (Maximum Marginal Relevance) search for diverse results
   - Handles document storage and retrieval operations
   - Provides efficient vector search and filtering capabilities

3. **Language Model Service**
   - Integrates with Ollama for local text generation
   - Manages prompt template processing and context integration
   - Handles response generation and formatting
   - Implements error handling and quality control

4. **Template Management Service**
   - Manages prompt template storage and retrieval
   - Handles template customization and validation
   - Integrates retrieved context with templates
   - Ensures proper formatting of generated responses

The system's architecture ensures that document retrieval and text generation are tightly integrated through the RAG pipeline, where retrieved document chunks are seamlessly incorporated into prompt templates to generate contextually relevant and accurate responses.

## Data Flow Architecture

The system implements three main data flows that work together to provide a seamless RAG (Retrieval-Augmented Generation) experience:

### 1. Document Processing Flow
```mermaid
graph LR
    A[Upload PDF] --> B[Split & Embed]
    B --> C[Store in Qdrant]
    C --> D[Ready for Search]
```

When users upload documents, the system automatically processes them into searchable chunks. Each document is split into semantic pieces (chunks), converted into vector embeddings, and stored in the Qdrant vector database for efficient retrieval.

### 2. Query Processing Flow
```mermaid
graph LR
    A[User Query] --> B[Vector Search]
    B --> C[Retrieve Context]
    C --> D[Generate Response]
```

When a user submits a query, the system performs a semantic search to find relevant document chunks. These chunks are then used as context for generating a response, ensuring that the output is grounded in the provided documents.

### 3. Text Generation Flow
```mermaid
graph LR
    A[Select Template] --> B[Add Context]
    B --> C[Generate Text]
    C --> D[Format Response]
```

The system uses customizable templates to structure the generation process. Retrieved document chunks are integrated into the template, which guides the language model to generate contextually relevant responses.