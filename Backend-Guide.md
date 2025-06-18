# Backend Implementation Guide

## Overview

The Bioethics's backend is built using FastAPI, providing an efficient API layer for the application. The backend handles document processing, text generation, and vector database operations.

## Architecture

### Components
1. **Main Entry (`app/main.py`)**
   - FastAPI application setup
   - Router configuration
   - API endpoint registration

2. **Routers (`app/routers/**`)**
   - `app/routers/retrieve.py`: Document retrieval endpoints
   - `app/routers/generate.py`: Text generation endpoints

3. **Services (`app/services/**`)**
   - `app/routers/retrieve.py`: Document retrieval services
   - `app/routers/generate.py`: Text generation services

4. **Core (`app/core/**`)**
   - `core/embeddings/embedding_model.py`: Provides text embedding functionality using HuggingFace models
   - `core/generator/language_model.py`: Implements text generation using Ollama integration
   - `core/retriever/retriever.py`: Manages vector store operations with Qdrant

## Implementation Details

### 1. Service Layer

#### Retrieval Service (`app/services/retrieval_service.py`)
```python
def perform_retrieval(
    documents: list[DocumentDict] | None,
    query: str,
    existing_collection: str | None,
    existing_qdrant_path: str | None,
    embedding_model: str,
) -> RetrievalResult:
    # Early return if no retrieval sources available
    if not documents and not (existing_collection and existing_qdrant_path):
        return {"results": [], "status": "success"}

    # Instantiate the retriever with the provided embedding model
    retriever = Retriever(model_name=embedding_model)

    # Set up the vector store
    if documents:
        # Convert JSON documents to LangChain Document objects
        docs = [json_to_document(doc) for doc in documents]
        retriever.create_vector_store(docs, collection_name="temp_collection")
    else:
        # Use existing vector store
        retriever.get_vector_store(
            qdrant_path=existing_qdrant_path, 
            collection_name=existing_collection
        )

    # Retrieve and format documents
    relevant_docs = retriever.retrieve_docs(query)
    response_data = [
        {"metadata": doc.metadata, "page_content": doc.page_content} 
        for doc in relevant_docs
    ]

    return {"results": response_data, "status": "success"}
```

#### Generation Service (`app/services/generation_service.py`)
```python
def generate_answer(prompt: str, generation_model: str) -> dict[str, Any]:
    try:
        model = get_model(generation_model)
        response = model.inference(prompt)
        return {"answer": response, "status_code": 200}
    except Exception as e:
        return {
            "answer": "Failed to generate response", 
            "error": str(e), 
            "status_code": 500
        }
```

### 2. Core Components

#### Retriever (`core/retriever/retriever.py`)

The Retriever class is responsible for managing document retrieval and vector store operations using Qdrant as the vector database.

##### Class Initialization
```python
def __init__(self, model_name: str | None = None):
    self.model_name = model_name
    self.embedding = get_embedding_model(self.model_name)
    self.qdrant_path: str = "data/vector_stores"
    self.collection_name: str = "default"
    self.db: Qdrant | None = None
```

##### Key Features

1. **Vector Store Management**
   - **Collection Creation**
     ```python
     def create_vector_store(self, documents: list[dict[str, Any]], collection_name: str = "temp_collection"):
         # Validates input documents
         if not documents:
             raise ValueError("No documents provided for vector store creation.")
         
         # Handles temporary collection cleanup
         if collection_name == "temp_collection":
             # Deletes existing temporary collection
             # Removes associated files
         
         # Creates new collection with specified documents
         self.db = Qdrant.from_documents(
             documents=documents,
             embedding=self.embedding,
             path=self.qdrant_path,
             collection_name=self.collection_name,
         )
     ```
   
   - **Vector Store Loading**
     ```python
     def get_vector_store(self, qdrant_path: str | None = None, collection_name: str | None = None):
         # Updates paths if provided
         if qdrant_path:
             self.qdrant_path = qdrant_path
         if collection_name:
             self.collection_name = collection_name
         
         # Initializes Qdrant client and retriever
         client = QdrantClient(path=self.qdrant_path)
         self.db = Qdrant(
             client=client,
             collection_name=self.collection_name,
             embeddings=self.embedding
         )
     ```

2. **Document Retrieval**
   ```python
   def retrieve_docs(self, query: str):
       # Validates vector store initialization
       if self.db is None:
           raise ValueError("Vector store is not initialized.")
       
       # Configures retriever with MMR search
       retriever = self.db.as_retriever(
           search_type="mmr",
           search_kwargs={"k": 5},
       )
       return retriever.invoke(query)
   ```

##### Implementation Details

1. **Vector Store Configuration**
   - Uses Qdrant as the vector database
   - Default storage path: `data/vector_stores`

2. **Collection Management**
   - Automatic cleanup of temporary collections
   - Persistent storage of vector embeddings
    ```python
    # Delete temp_collection before recreating
    if collection_name == "temp_collection":
        try:
            client = QdrantClient(path="data/vector_stores")
            client.delete_collection(collection_name)
            shutil.rmtree(Path("data/vector_stores") / collection_name, ignore_errors=True)
    ```

3. **Search Configuration**
   - Uses MMR (Maximum Marginal Relevance) search
   - Returns top 5 most relevant documents
    ```python
    retriever = self.db.as_retriever(
        search_type="mmr",
        search_kwargs={"k": 5},
    )
    ```

##### Usage Example

```python
# Initialize retriever
retriever = Retriever(model_name="sentence-transformers/all-MiniLM-L12-v2")

# Create new vector store
retriever.create_vector_store(
    documents=documents,
    collection_name="my_collection"
)

# Or load existing vector store
retriever.get_vector_store(
    qdrant_path="path/to/store",
    collection_name="existing_collection"
)

# Retrieve documents
results = retriever.retrieve_docs("search query")
```

#### Language Model (`core/generator/language_model.py`)

The LanguageModel class provides an interface for text generation using Ollama-based language models.

##### Class Initialization
```python
def __init__(self, model_name: str, generation_config: dict[str, Any] | None) -> None:
    if generation_config is None:
        generation_config = {}
    self.model_name = model_name
    self.generation_config = generation_config
    self.base_url = os.getenv("OLLAMA_BASE_URL", "http://localhost:11434")
    self.llm = None
```

##### Key Features

1. **Model Configuration**
   - **Environment Setup**
     - Configurable Ollama base URL via environment variable
     - Default URL: `http://localhost:11434`
   
   - **Generation Parameters**
     - Temperature (default: 0.8)
     - Maximum new tokens (default: 128)
     - Customizable through generation_config

2. **Model Loading**
   ```python
   def load(self) -> None:
       try:
           self.llm = Ollama(
               model=self.model_name,
               base_url=self.base_url,
               temperature=self.generation_config.get("temperature", 0.8),
               num_predict=self.generation_config.get("max_new_tokens", 128),
           )
       except Exception as e:
           logging.error("Error loading model via Ollama: %s", e)
           raise
   ```

3. **Text Generation**
   ```python
   def inference(self, prompt: str) -> str:
       try:
           return self.llm.invoke(prompt)
       except Exception as e:
           return f"Error: {e!s}"
   ```

##### Usage Example

```python
# Initialize language model
model = LanguageModel(
    model_name="llama2",
    generation_config={
        "temperature": 0.7,
        "max_new_tokens": 1024
    }
)

# Load the model
model.load()

# Generate text
response = model.inference("Your prompt here")
```

### 3. Data Flow

1. **Document Retrieval Flow**
   ```
   Client Request
   ↓
   Retrieval Service
   ↓
   Retriever
   ↓
   Vector Store (Qdrant)
   ↓
   Response
   ```

2. **Text Generation Flow**
   ```
   Client Request
   ↓
   Generation Service
   ↓
   Language Model
   ↓
   Response
   ```

### 4. Configuration

#### Retrieval Configuration
```python
    if model_name is None:
        model_name = os.getenv("EMBEDDING_MODEL_NAME", "intfloat/multilingual-e5-large-instruct")
    return HuggingFaceEmbeddings(model_name=model_name)
```

#### Generation Configuration
```python
# Model configuration
GENERATION_CONFIG = {
    "max_new_tokens": 1024,
    "temperature": 0.8
}
```

## Best Practices

### 1. API Design
- Use consistent endpoint naming
- Implement proper error handling
- Follow RESTful principles
- Use appropriate HTTP methods

### 2. Error Handling
```python
from fastapi import HTTPException

@router.post("/endpoint")
async def handle_request():
    try:
        # Implementation
        pass
    except Exception as e:
        raise HTTPException(
            status_code=500,
            detail=str(e)
        )
```

## Testing

### 1. Unit Tests
```python
def test_retrieve_endpoint():
    # Test retrieval functionality
    pass

def test_generate_endpoint():
    # Test generation functionality
    pass
```

### 2. Integration Tests
- Test API endpoints
- Test database operations
- Test model integration

## Troubleshooting

### Common Issues

1. **Ollama Connection Issues**
   - **Error**: "Error loading model via Ollama: Connection refused"
   - **Solutions**:
     - Verify Ollama server is running (`ollama list`)
     - Check OLLAMA_BASE_URL environment variable (default: http://localhost:11434)
     - Ensure Ollama service is accessible
     - Check if the specified model is available (`ollama pull <model_name>`)

2. **Vector Store Issues**
   - **Error**: "Vector store is not initialized"
   - **Solutions**:
     - Ensure `create_vector_store()` or `get_vector_store()` is called before retrieval
     - Verify collection exists in Qdrant
     - Check if `data/vector_stores` directory exists and has proper permissions
     - Validate collection name matches existing collection

3. **Document Processing Issues**
   - **Error**: "No documents provided for vector store creation"
   - **Solutions**:
     - Verify document list is not empty
     - Check document format (must contain "page_content" and "metadata")
     - Ensure documents are properly loaded before processing
     - Validate document encoding and content

4. **Model Generation Issues**
   - **Error**: "Error: <model_error_message>"
   - **Solutions**:
     - Check model configuration (temperature, max_new_tokens)
     - Verify model is properly loaded
     - Ensure sufficient system resources
     - Check prompt format and length

5. **Collection Management Issues**
   - **Error**: "Could not delete collection"
   - **Solutions**:
     - Check file system permissions
     - Verify collection is not in use
     - Ensure proper cleanup of temporary collections
     - Check disk space availability

## Resources

### Documentation
- [FastAPI Documentation](https://fastapi.tiangolo.com)
- [LangChain Documentation](https://python.langchain.com)
- [Qdrant Documentation](https://qdrant.tech/documentation)

### Tools
- FastAPI
- LangChain
- Qdrant
- pytest (for testing)