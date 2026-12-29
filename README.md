<div align="center">

# Full-Stack AI Studio

**A decoupled full-stack AI chat studio built with FastAPI, SQLite, Streamlit, Google Gemini, and Docker.**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-REST_Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Persistence-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Web_UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)

</div>

---

## Architecture

The Streamlit client has **zero LLM dependencies or API keys** and communicates exclusively with the FastAPI backend over HTTP JSON requests.

```text
Streamlit Chat UI (Port 8501) ◄── HTTP JSON ──► FastAPI Backend (Port 8000) ◄──► SQLite (chat_history.db)
                                                           │
                                                           ▼
                                                     Google Gemini
```

## Features
- **Decoupled Client-Server Design:** API keys, database logic, and Gemini calls stay isolated on the backend
- **Persistent SQLite Memory:** Stores and reloads multi-turn chat history across refreshes and restarts using parameterized SQL queries
- **Multi-Session Isolation:** Create, switch between, and clear separate chat sessions independently
- **Persona Switching & Pydantic Validation:** Dynamically swaps `system_prompt` personas and enforces `temperature` between `0.0` and `1.0`
- **Live HTTP & JSON Inspector:** Expandable panel displaying the exact `POST /chat` request and response payloads
- **Dockerized Backend:** Includes a production-style `Dockerfile` and `.dockerignore` for consistent backend execution

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Check backend, model, and SQLite database status |
| `GET` | `/sessions` | List all saved session IDs |
| `GET` | `/history/{session_id}` | Retrieve ordered message history for a session |
| `POST` | `/chat` | Save user prompt, send full session history to Gemini, and store the reply |
| `DELETE` | `/history/{session_id}` | Delete all saved messages for a specific session |

## Run Locally

1. **Clone & configure environment**
   ```bash
   git clone [https://github.com/ShaheenKhan-1/fullstack-ai-studio.git](https://github.com/ShaheenKhan-1/fullstack-ai-studio.git)
   cd fullstack-ai-studio
   cp .env.example .env
   ```
   Add your `GEMINI_API_KEY` inside `.env`.

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Start the FastAPI backend (Terminal 1)**
   ```bash
   uvicorn backend_api:app --reload
   ```
   *(Swagger UI docs available at `http://127.0.0.1:8000/docs`.)*

4. **Start the Streamlit frontend (Terminal 2)**
   ```bash
   streamlit run frontend_app.py
   ```

## Run Backend with Docker

```bash
# Build the backend image
docker build -t fullstack-ai-backend .

# Run the container (injecting .env at runtime)
docker run --rm -p 8000:8000 --env-file .env fullstack-ai-backend
```

Then run `streamlit run frontend_app.py` locally to connect to the containerized backend on port `8000`.