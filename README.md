RISE (Nolrise)

A multilingual study platform for exploring how students learn

Overview

RISE is a multilingual learning platform and a practical environment for experimenting with and evaluating mathematical and machine-learning models of how students learn.

Students use RISE to study. It currently uses the Google Gemini API to generate personalized study plans as structured JSON, and is being built to let students track their progress.

The longer-term goal is to investigate how statistical and computational methods can make learning more personalized: identifying not just whether a student is struggling, but what they are struggling to understand.

Project Status

Active development.

Component	Status
Backend	Nearly complete
PostgreSQL integration	Being finalized
Study plan generation (Gemini, structured JSON)	Working
Progress tracking	In development
Learning models	Planned, not yet implemented
Current Features
Personalized study plans generated with the Google Gemini API and returned as structured JSON
Multilingual learning support
Input validation with Pydantic before requests are processed
Fallback plan generator (being finalized) for when the AI service is slow or unavailable
Research Direction (Planned)

The following models are not yet implemented. I intend to explore models that:

Analyze student responses and identify patterns in their mistakes
Distinguish gaps in conceptual understanding from difficulties applying concepts
Estimate mastery of different topics
Group learners with similar needs

RISE provides the real learning environment where I hope to develop, test and evaluate these ideas.

Tech Stack
Language: Python 3.10+
Framework: FastAPI
Validation: Pydantic v2
Database: PostgreSQL with SQLAlchemy (integration being finalized)
AI integration: Google Gemini API
Server: Uvicorn
Architecture Highlights

Validated inputs. Student goals and baseline information are checked against defined schemas before processing, which reduces downstream errors.

Structured AI output. Validated data is passed to Gemini, which returns a study plan as JSON that the application can store and display.

Graceful fallback. A fallback generator is intended to keep study plans available during AI service delays or outages.

Nolrise/
├── backend/
│   └── app/
│       ├── __init__.py
│       ├── main.py
│       ├── core/
│       └── schemas/
│           └── plan.py
├── README.md
├── requirements.txt
├── .gitignore
└── ...

This project is proprietary and currently unlicensed. All rights reserved.
