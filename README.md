# L'Écho

**A pronunciation coach that scores *how* French learners speak (intonation, rhythm and stress) against native speakers, using shadowing, a practice technique backed by language-acquisition research.**

<img width="1370" height="903" alt="L'Écho dashboard" src="https://github.com/user-attachments/assets/6a4c074a-dfe2-4a32-b33b-4a9733f036ba" />

## Overview

Speech-to-text language apps mark a sentence "correct" as long as the words are right, even when it's delivered with a flat tone or an English rhythm. That is the plateau advanced learners hit. L'Écho is built around **shadowing**: learners speak along with a native recording, and the app compares the two acoustically. It scores pitch, rhythm and energy, then shows exactly where the learner drifted from the native speaker.

## Key Features

- **Shadowing practice**: native audio plays while the learner records over it, with headphone-leak detection
- **Prosody scoring**: 0–100 scores for pitch, rhythm and energy, plus an overall score
- **Interactive pitch-contour chart** overlaying the learner's voice on the native speaker's
- **Word-level feedback**: tips tied to specific words ("intonation dropped on *les amis*")
- **Karaoke-style transcript** synced to playback
- **Practice history** and progress dashboard
- **Authentication**: email/password and Google Sign-In (OAuth 2.0, JWT)

## Architecture

```mermaid
flowchart LR
    U[React SPA] --> I[NGINX Ingress]
    I --> A[FastAPI REST API]
    A -- scoring jobs --> Q[(AWS SQS)]
    Q --> W[Python audio workers<br/>scaled on Kubernetes]
    A --> DB[(PostgreSQL)]
    A --> S3[(AWS S3)]
    W --> DB
    W --> S3
```

L'Écho uses an **asynchronous, event-driven architecture**. The API accepts an upload and returns immediately, and audio analysis runs on a separate pool of workers fed by a message queue. That pool **scales horizontally on Kubernetes** without affecting API capacity.

## Technical Highlights

- **Digital signal processing**: pitch tracking (Praat/Parselmouth), Dynamic Time Warping alignment, noise reduction (SciPy)
- **Speech AI**: Whisper speech recognition and forced alignment for word-level feedback
- **Distributed job queue**: AWS SQS with a dead-letter queue and automatic retries
- **Containerized microservices**: Docker images deployed on Kubernetes behind a single-origin Ingress
- **Cloud-agnostic infrastructure layer**: the same code runs locally (SQLite, local disk) or in the cloud (PostgreSQL, S3, SQS)
- **Production readiness**: automated test suites, structured logging, health and readiness probes, a data-driven calibration of the scoring model

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS, wavesurfer.js, Web Audio API |
| Backend | Python, FastAPI, SQLAlchemy, REST, JWT, OAuth 2.0 |
| Audio / ML | NumPy, SciPy, Parselmouth (Praat), faster-whisper, Montreal Forced Aligner |
| Data | PostgreSQL (Supabase), AWS S3 |
| Infrastructure | AWS SQS, Docker, Docker Compose, Kubernetes, NGINX |
| Testing | pytest, Vitest, React Testing Library |
