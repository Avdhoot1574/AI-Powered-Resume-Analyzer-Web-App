# AI-Powered Resume Analyzer

An intelligent, full-stack resume analysis application that leverages Generative AI to evaluate a candidate's resume against a specific job description. The application delivers structured, actionable insights through an interactive dashboard, helping candidates identify skill gaps and improve their job application readiness.

## Key Features

- **Resume Processing** — Extracts resume content using LangChain Document Loaders.
- **AI-Powered Analysis** — Evaluates resumes against job descriptions using LLMs integrated through OpenRouter.
- **Resume-JD Matching** — Assesses the relevance of technical skills, experience, and qualifications against job requirements.
- **Detailed Insights** — Identifies candidate strengths, skill gaps, missing keywords, and areas for improvement.
- **Structured AI Responses** — Uses Pydantic schemas to ensure consistent, validated, and structured LLM outputs.
- **Interactive Dashboard** — Visualizes resume analysis and compatibility insights through a React-based interface.
- **REST API** — Provides backend services powered by FastAPI.

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Backend | Python, FastAPI |
| AI Framework | LangChain |
| Document Processing | LangChain Document Loaders |
| LLM Integration | OpenRouter API |
| Data Validation | Pydantic |
| API Architecture | REST API |

## System Architecture

```mermaid
flowchart TD
    A[React Frontend] --> B[Resume and Job Description]
    B --> C[FastAPI Backend]
    C --> D[LangChain Document Loader]
    D --> E[LangChain Processing Pipeline]
    E --> F[LLM via OpenRouter API]
    F --> G[Pydantic Structured Output]
    G --> H[FastAPI Response]
    H --> I[Interactive Analysis Dashboard]
```

## Application Workflow

1. The user uploads their resume and enters a target job description.
2. LangChain Document Loaders extract text from the resume.
3. The extracted content and job description are processed through LangChain.
4. The LLM evaluates the candidate's compatibility with the job requirements.
5. Pydantic validates and structures the generated analysis.
6. FastAPI returns the structured results to the React frontend.
7. The interactive dashboard presents detailed insights and recommendations.

## Project Objective

To simplify resume evaluation using Generative AI and demonstrate the practical integration of LLMs, structured output generation, document processing, REST APIs, and modern frontend technologies in a real-world full-stack application.

## Author

**Avdhoot Nakod**  
Computer Science Graduate | Software Developer | Generative AI Enthusiast
