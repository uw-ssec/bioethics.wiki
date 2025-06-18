# Frontend Implementation Guide

## Overview

The Bioethics's frontend is built using Streamlit, providing an interactive web interface for users to interact with.

## Architecture

### Components
1. **Main Application (`frontend/app.py`)**
   - Streamlit interface
   - API communication
   - Document processing

2. **Configuration (`frontend/config.py`)**
   - API endpoints
   - Model configurations
   - Template definitions
   - Styling parameters

3. **Utilities (`frontend/util/**`)**
   - File upload handling
   - Docx parser and formatter

## Implementation Details

### 1. User Interface

#### Main Layout
```python
st.title("Bioethics RAG Chatbot")
selected_template = st.selectbox(
    "Choose a prompt template",
    [*list(PROMPT_TEMPLATES.keys())],
    index=0
)
```

#### File Upload
```python
uploaded_files = st.file_uploader(
    "Attach documents (PDFs)",
    type=["pdf"],
    accept_multiple_files=True
)
```

#### Chat Interface
```python
if query := st.chat_input("Your question:"):
    st.session_state.messages.append({"role": "user", "content": query})
    with st.chat_message("user"):
        st.markdown(query)
```

### 2. API Integration

#### Document Retrieval
```python
def retrieve_response(query: str, documents: list[dict[str, Any]]) -> dict[str, Any]:
    response = requests.post(
        f"{API_BASE_URL}/retrieve/",
        json={
            "query": query,
            "documents": documents,
            "embedding_model": EMBEDDING_MODEL,
            "existing_collection": EXISTING_COLLECTION,
            "existing_qdrant_path": EXISTING_QDRANT_PATH,
        },
    )
```

#### Response Generation
```python
def generate_response(prompt: str) -> dict[str, Any]:
    response = requests.post(
        f"{API_BASE_URL}/generate/",
        json={"prompt": prompt, "generation_model": GENERATION_MODEL},
    )
```

### 3. Configuration

#### API Settings
All envs are defined in `frontend/config.py`, such as:
```python
API_BASE_URL = "http://localhost:8000/api"
EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L12-v2"
GENERATION_MODEL = "llama3.2"
```

#### Template System
```python
PROMPT_TEMPLATES = {
    "No Template": """
    Context:\n{context}\n\nQuestion: {query}
    """,
    "Research Summary": """
    You are a medical science expert...
    """,
    # ... other templates
}
```

### 3. Adding New Features

#### Adding New Templates
1. Edit `config.py`
2. Add new template to `PROMPT_TEMPLATES`
3. Update template selection in `app.py`

#### Customizing UI
1. Modify Streamlit components
2. Update styling
3. Add new interactive elements

## Best Practices

### 1. Code Organization
- Keep UI logic separate from business logic
- Use utility functions for common operations
- Maintain clear function documentation

### 2. Error Handling
- Implement proper error catching
- Provide user-friendly error messages
- Log errors for debugging

### 3. Performance Optimization
- Cache expensive operations
- Optimize file uploads
- Implement proper state management

### 4. Security (nice to have)
- Validate user inputs
- Sanitize file uploads
- Secure API communications

## Testing

### 1. Unit Tests
```python
def test_retrieve_response():
    # Test retrieval functionality
    pass

def test_generate_response():
    # Test generation functionality
    pass
```

### 2. Integration Tests
- Test API integration
- Test file processing
- Test template system

## Troubleshooting

### Common Issues

1. **Document Retrieval Issues**
   - **Error**: "❌ Retrieval API failed: {error}"
   - **Solutions**:
     - Verify `API_BASE_URL` in `config.py` is correct (default: "http://localhost:8000/api")
     - Check if backend server is running on port 8000
     - Ensure documents are properly formatted with "page_content" and "metadata"
     - Verify `EMBEDDING_MODEL` configuration matches available models

2. **Text Generation Issues**
   - **Error**: "❌ Generation API failed: {error}"
   - **Solutions**:
     - Check if Ollama is running and accessible
     - Verify `GENERATION_MODEL` in `config.py` is installed (`ollama pull llama3.2`)
     - Ensure prompt template contains required placeholders (`{context}` and `{question}`)
     - Check if the model has sufficient system resources

3. **File Processing Issues**
   - **Error**: "⚠️ Failed to process uploaded files"
   - **Solutions**:
     - Verify uploaded files are PDF format
     - Check if files are not corrupted
     - Ensure files are readable and not password protected
     - Verify sufficient disk space for processing

## Resources

### Documentation
- [Streamlit Documentation](https://docs.streamlit.io)
- [Python-docx](https://python-docx.readthedocs.io)

### Tools
- Streamlit
- Python-docx
- pytest (for testing)