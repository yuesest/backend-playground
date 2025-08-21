# FastAPI Project

This is a basic FastAPI project template.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the server:
```bash
uvicorn main:app --reload
```

## API Endpoints

- GET `/`: Returns a welcome message
- GET `/items/{item_id}`: Returns item details with optional query parameter