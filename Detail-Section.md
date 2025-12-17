Welcome to the **Detail Section**.

This page is a lightweight technical guide for onboarding and keeping the team aligned.

---

## 🧱 Project Features (high level)

- Authentication + user profiles
- Challenges between students (create, join, validate, history)
- XP / levels / badges / streaks (gamification loop)
- Leaderboards
- Optional real-time updates (notifications, presence, live updates)
- Optional admin tools (user management / moderation / system overview)

---

## 🧰 Stack Overview

### Frontend
- React (UI + routing)

### Backend
- Node.js + Fastify (REST API)
- Optional: WebSocket layer for real-time features

### Database
- SQLite (MVP)
- Planned: Postgres (recommended for concurrency and scaling)

### Infra / DevOps
- Docker / Docker Compose
- Nginx reverse proxy
- ModSecurity (WAF) if enabled
- Vault for secrets (if enabled)
- Prometheus + Grafana (metrics)
- ELK (centralized logs)

---

## 🚀 Local Run (Quickstart)

### Prerequisites
- Docker + Docker Compose
- Make (recommended)

### Typical commands
```bash
cp .env.example .env
make up
