# To-Do App Backend

A FastAPI backend for the Todo application with SQLite database.

## Features

- CRUD operations for todos
- SQLite database
- CORS enabled for frontend integration
- RESTful API endpoints

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the server:
```bash
python main.py
```

The API will be available at `http://localhost:8000`

## API Endpoints

- `GET /` - Health check
- `GET /todos` - Get all todos
- `POST /todos` - Create a new todo
- `GET /todos/{id}` - Get a specific todo
- `PUT /todos/{id}` - Update a todo
- `DELETE /todos/{id}` - Delete a todo

## API Documentation

Visit `http://localhost:8000/docs` for interactive API documentation.

