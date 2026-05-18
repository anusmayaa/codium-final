# CodiumV1

A full-stack DSA and SQL learning platform with an integrated code execution engine, quiz system, and AI-powered quiz generation.

---

## Project Structure

```
CodiumV1-main/
├── codium_backend/     # Django REST Framework API
└── codium_frontend/    # React.js SPA
```

---

## Features

**Learning**
- Topic-based DSA and SQL learning pages with structured content stored in the database
- DSA and SQL problem sheets organized by topic and difficulty

**Code Execution**
- In-browser code editor powered by CodeMirror with syntax highlighting
- Server-side code execution supporting Python, C, and Java
- Hidden test case evaluation with verdicts: AC, WA, TLE, CE, RE
- Points awarded on first-time accepted submissions (Easy: 10, Medium: 30, Hard: 50)

**Quiz System**
- Topic-based MCQ quizzes pulled from the database
- AI-powered custom quiz generation from uploaded PDFs using the Groq API (Llama 3.3 70B)
- Quiz history saved per user

**User System**
- Session-based authentication (signup, login, logout)
- User profiles with points, solved problem count, and bio
- Admin panel for adding problems with hidden test cases

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, CodeMirror 6, CSS Modules |
| Backend | Django, Django REST Framework |
| Database | SQLite (development) |
| AI | Groq API — Llama 3.3 70B |
| PDF Parsing | PyMuPDF (fitz) |
| Code Execution | subprocess (Python, GCC, JDK) |

---

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+
- GCC (for C execution)
- JDK (for Java execution)
- A [Groq API key](https://console.groq.com/)

### Backend Setup

```bash
cd codium_backend
pip install -r requirements.txt
```

Create a `.env` file in `codium_backend/`:
```
GROQ_API_KEY=your_groq_api_key_here
```

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Frontend Setup

```bash
cd codium_frontend
npm install
npm start
```

The frontend runs on `http://localhost:3000` and the backend on `http://localhost:8000`.

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/signup/` | Register a new user |
| POST | `/api/login/` | Log in |
| GET | `/api/problems/` | List all problems |
| POST | `/api/problems/add/` | Add a problem with test cases |
| POST | `/api/submit/` | Submit code for evaluation |
| GET | `/api/quiz/questions/?topic=` | Get MCQs by topic |
| POST | `/api/quiz/generate/` | Generate quiz from PDF |
| GET | `/api/topic-content/?topic=&category=` | Get topic learning content |
| GET | `/api/profile/` | Get current user stats |

---

## Code Execution Security

Submitted code is checked against a blocklist of forbidden keywords (`os.`, `subprocess`, `eval`, `exec`, `open`, etc.) before execution. Each submission runs in a temporary file with a 2-second timeout.

---

## Notes

- This project is configured for local development. `DEBUG=True` and `SECRET_KEY` must be changed before any production deployment.
- The SQLite database is not suitable for production; migrate to PostgreSQL or another production-grade database.
- Java execution writes `Main.java` to the working directory; ensure the class is named `Main`.
