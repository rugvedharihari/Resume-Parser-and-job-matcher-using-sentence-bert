### AI-Powered Resume Screening & Recruitment Analytics Platform

# Resume Screener

A cloud-ready Resume Screening system built using FastAPI, Sentence-BERT, and spaCy NER to extract candidate skills and compute semantic similarity between resumes and multiple job descriptions. The goal is to provide a simple, scalable, data-driven approach for candidate evaluation.

## Overview
The system parses resumes, identifies key skills using spaCy NER, generates embeddings using Sentence-BERT, and ranks candidates or job roles based on cosine similarity. All heavy NLP tasks run asynchronously to ensure fast, non-blocking API performance.

## Key Features
- **Skill Extraction with spaCy NER**  
  Identifies technologies, tools, and domain-specific keywords from PDF resumes.

- **Semantic Matching with Sentence-BERT**  
  Converts resumes and job descriptions into vector embeddings and computes similarity scores for ranking.

- **Asynchronous Processing**  
  Background inference using Celery and Redis enables distributed, scalable processing.

- **REST API with FastAPI**  
  Exposes clean API endpoints for uploading resumes, fetching parsed entities, and retrieving similarity results.

- **Database Integration**  
  MongoDB used to store parsed resumes, embeddings, job descriptions, and similarity outputs.

- **Docker-Ready Architecture**  
  Easily deployable on cloud platforms with support for CI/CD pipelines.

## How It Works
1. A resume is uploaded through the API.  
2. A background task extracts text and entities using spaCy NER.  
3. Sentence-BERT generates embeddings for the resume and available job descriptions.  
4. Cosine similarity is calculated to determine the best job matches.  
5. Results are stored in MongoDB and returned via FastAPI.

## Output
- Extracted skills and entities  
- Cleaned resume text sections  
- Resume and job embeddings  
- Similarity scores and best-matched roles  
- Missing or recommended skills

## Recommended Resume Structure
Works best with resumes containing sections such as: EDUCATION, EXPERIENCE, PROJECTS, and SKILLS.

## Project Structure
A modular layout separating API routes, NLP models, database utilities, and worker processes for clean and scalable development.

