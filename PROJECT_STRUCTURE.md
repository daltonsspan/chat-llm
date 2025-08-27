# LLM Chat Assistant - Project Structure

## Overview
A local AI chat application built with FastAPI backend and React frontend, designed to run Large Language Models locally on your machine.

## Project Structure

```
llm-chat-assistant/
├── backend/
│   ├── app.py              # FastAPI backend with LLM integration
│   ├── requirements.txt    # Python dependencies
│   └── run.sh             # Backend startup script
├── frontend/
│   ├── package.json       # Node.js dependencies
│   ├── public/
│   │   ├── index.html     # Main HTML template
│   │   └── favicon.ico    # App icon
│   └── src/
│       ├── App.js         # Main React component
│       ├── App.css        # Main styles
│       ├── index.js       # React entry point
│       ├── index.css      # Global styles
│       └── components/
│           └── ChatInterface.js  # Chat UI component
└── .gitignore             # Git ignore patterns
```

## Key Features

### Backend (FastAPI)
- **Model Integration**: Uses TinyLlama-1.1B-Chat model with 8-bit quantization
- **API Endpoint**: `/generate` for text generation
- **GPU Support**: Automatic CUDA detection and utilization
- **Memory Optimization**: 8-bit quantization for reduced memory footprint

### Frontend (React)
- **Modern UI**: Clean, responsive chat interface
- **Real-time Chat**: Live message exchange with the AI model
- **Loading States**: Visual feedback during AI processing
- **Responsive Design**: Works on desktop and mobile devices

## Code Quality Highlights

### Backend
- Clean FastAPI structure with proper error handling
- Efficient model loading with quantization
- Comprehensive logging and debugging
- CORS configuration for frontend integration
- Pydantic models for request validation

### Frontend
- Functional React components with hooks
- Clean component architecture
- Proper state management
- Error handling and user feedback
- Modern CSS with Tailwind-like classes

## Setup Requirements

### Backend
- Python 3.8+
- PyTorch with CUDA support (optional)
- Hugging Face token (for model access)

### Frontend
- Node.js 14+
- npm or yarn package manager

## Getting Started

1. **Backend**: Install dependencies and run `python app.py`
2. **Frontend**: Install dependencies and run `npm start`
3. **Access**: Open browser to `http://localhost:3000`

## Technical Stack

- **Backend**: FastAPI, PyTorch, Transformers, Uvicorn
- **Frontend**: React 18, Modern JavaScript, CSS3
- **AI**: Hugging Face Transformers, TinyLlama model
- **Architecture**: RESTful API with real-time chat interface 