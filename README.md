# Student Exam Portal API

A robust FastAPI backend for managing student exams, built with scalability and ease of integration in mind. Perfect for educational institutions looking to digitize their assessment processes.

## Key Features

- **Student Management**: Secure registration and authentication system
- **Test Administration**: Create and manage exams with multiple-choice questions
- **Results Tracking**: Monitor student attempts and performance analytics
- **Cross-Origin Support**: Built-in CORS for seamless frontend integration
- **Flexible Deployment**: Environment-driven configuration for any hosting environment

## Quick Start

1. **Clone and Install**
   ```bash
   git clone <repository-url>
   cd exam-portal
   pip install -r backend/requirements.txt
   ```

2. **Configure Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your settings
   ```

3. **Launch the Server**
   ```bash
   python main.py
   ```

The API will be available at `http://localhost:8000` with interactive docs at `/docs`.

## Configuration

Customize the deployment through environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | Database connection string | `sqlite:///./exam_portal.db` |
| `HOST` | Server bind address | `127.0.0.1` |
| `PORT` | Server port | `8000` |
| `RELOAD` | Auto-reload in development | `true` |

## Production Deployment

For live environments:

1. Disable reload: `RELOAD=false`
2. Use Gunicorn for production serving:
   ```bash
   gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker
   ```
3. Consider Docker for containerized deployment

## API Reference

Full interactive documentation is available at `/docs` when running locally. Key endpoints include:

- `POST /students/` - Register new students
- `GET /tests/` - List available exams
- `POST /tests/` - Create new tests
- `POST /attempts` - Submit exam attempts

## Security & CORS

CORS is configured to allow frontend applications to connect securely. In production, restrict origins in `backend/main.py` to your frontend domains.

## Project Overview

Here's what each component does:

- **`main.py`**: Application entry point with configurable server settings
- **`backend/main.py`**: Core FastAPI setup with routing and middleware
- **`backend/database/__init__.py`**: Database connection and session management
- **`backend/models/`**: Data models and validation schemas
- **`backend/routes/`**: API endpoint definitions
- **`backend/requirements.txt`**: Python package dependencies
- **`.env.example`**: Template for environment configuration
- **`.gitignore`**: Excludes sensitive/temporary files from version control
