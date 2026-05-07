dhruv613/Zyro-Chat-# Zyro - PDF Chat Application

## Overview
Zyro is a powerful PDF chat application built with Streamlit and LlamaIndex, powered by Google's Gemini AI. Users can upload PDF documents and ask questions about them using natural language.

**Current State**: Fully functional and deployed on Replit
**Last Updated**: October 20, 2025

## Key Features
- PDF upload and processing with drag-and-drop interface
- AI-powered chat using Google Gemini 2.0 Flash model
- Automatic document indexing with persistent storage
- Streaming responses for real-time interaction
- File validation (PDF only, 50MB limit)
- Comprehensive error handling and logging

## Project Architecture

### Technology Stack
- **Frontend**: Streamlit (web UI framework)
- **AI/ML**: 
  - LlamaIndex Core (document indexing and retrieval)
  - Google Gemini 2.0 Flash (language model)
  - Google Text Embedding 004 (embeddings)
- **Language**: Python 3.11

### Project Structure
```
/
├── app.py                    # Main Streamlit application
├── config.py                 # Configuration settings (fallback for API key)
├── requirements.txt          # Python dependencies
├── .streamlit/
│   └── config.toml          # Streamlit server configuration (port 5000)
├── data/                    # Uploaded PDF storage
├── storage/                 # Vector index storage (persisted)
└── replit.md               # This file
```

### Key Configuration
- **Port**: 5000 (configured in .streamlit/config.toml)
- **Host**: 0.0.0.0 (allows Replit proxy access)
- **Model**: gemini-2.0-flash (Google Gemini)
- **Embeddings**: text-embedding-004 (Google)
- **File Size Limit**: 50MB per PDF
- **CORS**: Disabled for Replit iframe compatibility

## Environment Variables
- `GOOGLE_API_KEY`: Required - Google Gemini API key for AI functionality

## Deployment
- **Type**: Autoscale deployment
- **Command**: `streamlit run app.py --server.port=5000 --server.address=0.0.0.0`
- **Suitable for**: Stateless web application (uses file-based persistent storage)

## Recent Changes (October 20, 2025)
1. Fixed deprecated model name from `gemini-1.5-flash` to `gemini-2.0-flash`
2. Cleaned up requirements.txt to remove conflicting packages (gpt-index, old llama-index)
3. Configured Streamlit for Replit environment:
   - Port 5000 binding
   - 0.0.0.0 host address
   - CORS and XSRF protection disabled for iframe compatibility
4. Updated .gitignore to exclude Replit-specific directories and generated files
5. Set up deployment configuration for autoscale

## Development Notes
- The application uses persistent storage for vector indices (storage/ directory)
- PDFs are stored in the data/ directory
- Existing PDFs in data/ are automatically indexed on startup
- The app uses absolute paths to avoid working directory issues
- Logging is configured at INFO level for debugging


## Overview
Zyro is a powerful PDF chat application built with Streamlit and LlamaIndex, powered by Google's Gemini AI. Users can upload PDF documents and ask questions about them using natural language.

**Current State**: Fully functional and deployed on Replit
**Last Updated**: October 20, 2025

## Key Features
- PDF upload and processing with drag-and-drop interface
- AI-powered chat using Google Gemini 2.0 Flash model
- Automatic document indexing with persistent storage
- Streaming responses for real-time interaction
- File validation (PDF only, 50MB limit)
- Comprehensive error handling and logging

## Project Architecture

### Technology Stack
- **Frontend**: Streamlit (web UI framework)
- **AI/ML**: 
  - LlamaIndex Core (document indexing and retrieval)
  - Google Gemini 2.0 Flash (language model)
  - Google Text Embedding 004 (embeddings)
- **Language**: Python 3.11

### Project Structure
```
/
├── app.py                    # Main Streamlit application
├── config.py                 # Configuration settings (fallback for API key)
├── requirements.txt          # Python dependencies
├── .streamlit/
│   └── config.toml          # Streamlit server configuration (port 5000)
├── data/                    # Uploaded PDF storage
├── storage/                 # Vector index storage (persisted)
└── replit.md               # This file
```

### Key Configuration
- **Port**: 5000 (configured in .streamlit/config.toml)
- **Host**: 0.0.0.0 (allows Replit proxy access)
- **Model**: gemini-2.0-flash (Google Gemini)
- **Embeddings**: text-embedding-004 (Google)
- **File Size Limit**: 50MB per PDF
- **CORS**: Disabled for Replit iframe compatibility

## Environment Variables
- `GOOGLE_API_KEY`: Required - Google Gemini API key for AI functionality

## Deployment
- **Type**: Autoscale deployment
- **Command**: `streamlit run app.py --server.port=5000 --server.address=0.0.0.0`
- **Suitable for**: Stateless web application (uses file-based persistent storage)

## Recent Changes (October 20, 2025)
1. Fixed deprecated model name from `gemini-1.5-flash` to `gemini-2.0-flash`
2. Cleaned up requirements.txt to remove conflicting packages (gpt-index, old llama-index)
3. Configured Streamlit for Replit environment:
   - Port 5000 binding
   - 0.0.0.0 host address
   - CORS and XSRF protection disabled for iframe compatibility
4. Updated .gitignore to exclude Replit-specific directories and generated files
5. Set up deployment configuration for autoscale

## Development Notes
- The application uses persistent storage for vector indices (storage/ directory)
- PDFs are stored in the data/ directory
- Existing PDFs in data/ are automatically indexed on startup
- The app uses absolute paths to avoid working directory issues
- Logging is configured at INFO level for debugging

