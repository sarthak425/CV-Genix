# AI Resume Builder

An AI-powered resume builder with:

- React frontend
- Spring Boot backend
- local Ollama integration for resume generation
- resume rating and ATS-style feedback
- multi-template resume previews and PDF export
- live jobs search powered by a backend proxy
- profile-based saved resume history
- job-description matching and tailoring insights
- live interview question generation

## Project Structure

- `Resume_frontend`: Vite + React UI
- `Create-Resume`: Spring Boot API

## Key Features

### Core Workflow

- Generate resumes from a free-form candidate description
- Paste a job description to tailor the generated resume
- Preview multiple resume templates before export
- Save downloaded resumes to a signed-in profile
- Upload `.txt`, `.pdf`, or `.docx` resumes for ATS-style scoring
- Generate interview questions from a resume summary and target role

### Smart Improvement Engine

- View keyword match, missing keywords, and bullet rewrite suggestions
- Improve wording with stronger action verbs
- Generate interview questions from the resume and target role
- Create a personal portfolio page from resume content
- Save multiple resume versions for different roles
- Analyze LinkedIn profile positioning and skill coverage
- Use voice input to speed up resume drafting
- Browse a LinkedIn-style live job board with filters and saved jobs

## Frontend Setup

1. Go to `Resume_frontend`
2. Copy `.env.example` to `.env`
3. Install dependencies
4. Run the dev server

Example:

```bash
cd Resume_frontend
cp .env.example .env
npm install
npm run dev
```

## Backend Setup

The backend expects:

- MySQL
- Ollama running locally or through a configured URL

Set these environment variables before starting:

```bash
DB_USERNAME=root
DB_PASSWORD=your_password
APP_CORS_ALLOWED_ORIGINS=http://localhost:5173
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.1
JSEARCH_API_KEY=your_rapidapi_jsearch_key
```

Then run:

```bash
cd Create-Resume
mvn spring-boot:run
```

## Production / Demo Notes

- Frontend API base URL is controlled by `VITE_API_BASE_URL`
- Backend CORS is controlled by `APP_CORS_ALLOWED_ORIGINS`
- Ollama host and model are configurable through environment variables
- Route-level lazy loading is enabled in the frontend build
- Protected routes now guard profile access
- The frontend accepts both direct JSON responses and wrapped API payloads, which avoids brittle `response.data` assumptions
- Live job search is served from `/api/v1/jobs/search`
- To include LinkedIn listings and direct apply links, set `JSEARCH_API_KEY` (RapidAPI JSearch free tier)
- To hide specific companies/listings from job results, set `app.jobs.exclude-keywords` (comma-separated) in backend properties

## Suggested Demo Flow

1. Open landing page
2. Go to resume builder
3. Paste a candidate summary
4. Paste a real job description
5. Generate the resume
6. Show match score and bullet rewrite suggestions
7. Open template chooser and preview designer
8. Download and save to profile
9. Show ATS rating from uploaded resume
