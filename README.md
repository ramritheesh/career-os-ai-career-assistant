# Career.OS — AI Career Assistant

A full-stack career assistance prototype built with React, Vite, Express 5, and MongoDB that supports JWT authentication, user career profiles, PDF resume parsing, keyword and semantic job matching, resume analysis, match explanations, and a career chat assistant with persistent per-user history.

![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Driver%207.7-47A248?logo=mongodb&logoColor=white)
![Embeddings](https://img.shields.io/badge/Embeddings-all--MiniLM--L6--v2-FF9D00)
![Tests](https://img.shields.io/badge/Automated%20Tests-None-9CA3AF)

---

## Problem Statement

Job seekers frequently review role compatibility and tailor resumes across fragmented tools without persistent context linking their profile, parsed PDF resume, and saved job descriptions. Career.OS consolidates resume text extraction, rule-based and embedding-based job matching, and RAG-assisted Q&A behind a single authenticated interface.

---

## Key Features (Verified in Code)

- **JWT & Password Authentication (`backend/server.js`, `backend/middleware/authMiddleware.js`):** Supports account registration, login (`bcrypt` password hashing), token expiry checking, and protected user endpoints.
- **Career Profile & Job CRUD (`backend/server.js`):** Persists user skills/profile records and job listings in MongoDB (`ai-career-assistant` database), with optional demo job seeding via `backend/seed-job-details.js`.
- **PDF Resume Upload & Skill Extraction (`multer`, `pdf-parse`):** Accepts `.pdf` uploads up to 5 MB, extracts plain text, and identifies technical skills from stored resume content.
- **Keyword, Semantic & Hybrid Job Matching (`semanticMatcher.js`, `finalMatcher.js`):**
  - Computes local dense embeddings using `@huggingface/transformers` (`Xenova/all-MiniLM-L6-v2`) and cosine similarity (`similarityService.js`).
  - Combines keyword and semantic match scores via weighted blending (`40%` keyword + `60%` semantic in `finalMatcher.js`).
- **Resume Analysis, Match Explanation & Career Chat (`routes/resumeAnalysis.js`, `routes/matchExplanation.js`, `routes/careerChat.js`):**
  - Builds a per-user retrieval context from profile, resume, and job documents (`ragService.js`).
  - Uses `geminiService.js` to attempt configured model identifiers with automatic fallback to `local-rag-fallback` (`generateLocalFallback`) when Gemini API calls fail or `GEMINI_API_KEY` is unavailable, storing per-user chat history in MongoDB.

---

## Architecture Overview

```mermaid
flowchart TD
    UI["React 19 + Vite Frontend (frontend/)"] -->|HTTP / JSON + JWT| API["Express 5 API (backend/server.js)"]
    API --> Auth["JWT + bcrypt Middleware"]
    API --> DB[("MongoDB: users, profiles, jobs, resumes, chatHistory")]
    API --> PDF["multer (5 MB PDF) + pdf-parse"]
    API --> Match["semanticMatcher + finalMatcher (40% Keyword / 60% Semantic)"]
    Match --> Embed["@huggingface/transformers (Xenova/all-MiniLM-L6-v2)"]
    API --> RAG["ragService.js -> geminiService.js"]
    RAG -->|Configured & reachable| Gemini["Google Gemini API (@google/genai)"]
    RAG -->|API failure / missing key| Fallback["Deterministic local-rag-fallback"]
```

---

## Screenshots

### 1. Dashboard
![Career.OS Dashboard](docs/screenshots/dashboard.png)

### 2. AI-Powered Job Matches
![Career.OS Job Matches](docs/screenshots/job-matches.png)

### 3. Resume Analysis
![Career.OS Resume Analysis](docs/screenshots/resume-analysis.png)

### 4. Explain My Match
![Career.OS Explain My Match](docs/screenshots/explain-match.png)

### 5. Career AI Chat
![Career.OS Career AI Chat](docs/screenshots/career-chat.png)

---

## Technology Stack & Project Structure

- **Frontend:** React `19.2`, Vite `8.3`, `react-markdown`, `oxlint`
- **Backend:** Node.js (CommonJS), Express `5.2`, MongoDB Node Driver `7.7`, `jsonwebtoken`, `bcrypt`, `multer`, `pdf-parse`, `cors`, `dotenv`
- **Embeddings & LLM:** `@huggingface/transformers` (`Xenova/all-MiniLM-L6-v2`), `@google/genai` (with `local-rag-fallback`)

```text
career-os-ai-career-assistant/
├── backend/
│   ├── middleware/
│   │   └── authMiddleware.js      # JWT verification middleware
│   ├── routes/
│   │   ├── careerChat.js          # /api/chat/{history,retrieve,ask}
│   │   ├── matchExplanation.js    # /api/jobs/:id/explain-match
│   │   └── resumeAnalysis.js      # /api/resume/analyze
│   ├── services/
│   │   ├── embeddingService.js    # Xenova/all-MiniLM-L6-v2 loader
│   │   ├── similarityService.js   # Cosine similarity helpers
│   │   ├── semanticMatcher.js     # Embedding-based job scoring
│   │   ├── finalMatcher.js        # 40% keyword / 60% semantic score combiner
│   │   ├── resumeAnalyzer.js      # Resume vs job alignment analysis
│   │   ├── ragService.js          # Document deduplication & retrieval context
│   │   ├── geminiService.js       # Gemini client + local-rag-fallback
│   │   ├── test-embeddings.js     # Standalone manual embedding script
│   │   └── test-similarity.js     # Standalone manual similarity script
│   ├── seed-job-details.js        # Standalone job seed script
│   ├── server.js                  # Express app, auth, profile, jobs & resume endpoints
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/            # CareerChat, Login, Register, ResumeAnalysis
│   │   ├── utils/                 # auth.js, authApi.js
│   │   ├── App.jsx
│   │   ├── CareerInsights.jsx
│   │   ├── JobCard.jsx
│   │   ├── JobDetails.jsx
│   │   └── JobManager.jsx
│   ├── package.json
│   └── .env.example
├── docs/screenshots/              # Captured UI screenshots
└── README.md
```

---

## Setup & Installation

### Prerequisites
- Node.js and `npm`
- Running MongoDB instance (`MONGO_URI`)
- Optional: Google Gemini API key (`GEMINI_API_KEY`; without a working key/model response, chat and match explanations fall back to `local-rag-fallback`)

### 1. Backend Setup (`career-os-ai-career-assistant/backend`)
```bash
git clone https://github.com/ramritheesh/career-os-ai-career-assistant.git
cd career-os-ai-career-assistant/backend

npm install
cp .env.example .env
```

Set required variables in `backend/.env` (`MONGO_URI` and `JWT_SECRET` are mandatory; `server.js` exits if either is missing):
```dotenv
MONGO_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
JWT_SECRET=replace_with_a_long_random_secret
PORT=5000
```

Optionally seed sample job records and start the server:
```bash
node seed-job-details.js
node server.js
```

### 2. Frontend Setup (`career-os-ai-career-assistant/frontend`)
```bash
cd ../frontend
npm install
cp .env.example .env
```

`frontend/.env.example`:
```dotenv
VITE_API_URL=http://localhost:5000
```

Start the Vite dev server or create a production bundle (`frontend/dist/`):
```bash
npm run dev
npm run build
npm run lint
```

---

## API Endpoints

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/`, `/api/health` | No | Service and health check |
| `POST` | `/api/auth/register`, `/api/auth/login` | No | Account registration and JWT login |
| `GET` | `/api/auth/me` | JWT | Current authenticated user |
| `GET/POST/PUT/DELETE` | `/api/profile` | JWT | Career profile CRUD |
| `GET/POST/PUT/DELETE` | `/api/jobs`, `/api/jobs/:id` | Mixed (`GET` public, writes JWT) | Job listings management |
| `GET` | `/api/jobs/matches`, `/api/jobs/semantic-matches`, `/api/jobs/final-matches` | JWT | Keyword, semantic, and 40/60 hybrid matches |
| `POST` | `/api/jobs/:id/explain-match` | JWT | RAG + Gemini (or local fallback) match explanation |
| `POST/GET/DELETE` | `/api/resume/upload`, `/api/resume` | JWT | PDF upload (5 MB max) and resume management |
| `POST/GET` | `/api/resume/extract-skills`, `/api/resume/skills`, `/api/resume/analyze` | JWT | Skill extraction and resume analysis |
| `GET/DELETE/POST` | `/api/chat/history`, `/api/chat/retrieve`, `/api/chat/ask` | JWT | Persistent RAG career chat & context retrieval |

---

## Testing & Verification Status

- **Automated Tests:** **None configured.** `backend/package.json` `"test"` exits with `"Error: no test specified"`. Two standalone manual scripts (`backend/services/test-embeddings.js` and `backend/services/test-similarity.js`) exist for ad-hoc local embedding checks.
- **CI/CD:** **None configured** (`.github/workflows/` absent).
- **Author Notes:** Features were exercised manually during local development; automated end-to-end tests and security audits have not been run.

---

## Limitations, Security & Engineering Notes

- **Attempted Gemini Model Identifiers & Fallback:** `backend/services/geminiService.js` configures `MODEL_NAMES = ["gemini-3.5-flash-lite", "gemini-3.8-flash", "gemini-3.7-flash", "gemini-3.6-flash", "gemini-3.5-flash"]` as the model identifiers attempted by the current implementation (not claims of officially supported Gemini API model names). If those requests are rejected by the Gemini API or `GEMINI_API_KEY` is absent, requests return `local-rag-fallback` responses (`generateLocalFallback`).
- **Public `/uploads` Static Route:** `backend/server.js` mounts `app.use("/uploads", express.static(uploadsFolder))`, exposing uploaded PDF resumes without authentication.
- **Permissive CORS & Missing Rate Limiting:** `backend/server.js` uses `app.use(cors())` without origin restrictions and implements no rate limiting.
- **Hardcoded Frontend API URL:** While `frontend/src/utils/authApi.js`, `App.jsx`, and `CareerChat.jsx` read `VITE_API_URL`, `frontend/src/JobManager.jsx` hardcodes `http://localhost:5000`.
- **Template & Licensing:** Vite template files (`frontend/README.md`, `frontend/src/assets/hero.png`, `react.svg`, `vite.svg`) remain in the repo, and no `LICENSE` file is currently present.

---

## Author

**Ram Ritheesh**
- GitHub: [github.com/ramritheesh](https://github.com/ramritheesh)
