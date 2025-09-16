# Congressional-HackAThon-7.0
# Provisional Congressional Transcript Service

🚀 Hackathon-ready scaffold for near real-time transcripts of U.S. Congressional hearings.

## Features
- Ingest HLS/MP4 hearing clips
- Automatic Speech Recognition (pluggable: Whisper, Azure, AWS)
- Speaker diarization + tentative identification
- Timestamped transcript JSON
- Guardrailed LLM summaries with citations to timestamps
- REST API with FastAPI (`/hearings/:id/transcript`, `/hearings/:id/summary`)
- Minimal accessible web viewer (HTML/JS)
- Dockerized for easy deployment

---

## Quickstart

```bash
git clone https://github.com/YOURUSER/congress-provisional-transcripts.git
cd congress-provisional-transcripts
cp .env.template .env
docker compose up --build
