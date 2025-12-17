Welcome to the **Detail Section**.

This page is a lightweight technical guide to help the team stay aligned and make onboarding easier.

---

## ✨ Core Features

* Authentication and user profiles  
* **Challenges between students** (create, join, validate, history)  
* Gamification loop: **XP / levels / badges / streaks**  
* Leaderboards (global and/or per category)  
* Optional: real-time updates (notifications, presence, live challenge events)  
* Optional: admin tools (user management, moderation, system overview)  

---

## 🧰 Stack Overview

**Frontend**
* React (UI + routing)

**Backend**
* Node.js + Fastify (REST API)
* Optional: WebSocket layer for real-time features

**Database**
* SQLite (MVP)
* Planned: Postgres (recommended for concurrency and scaling)

**Infra / DevOps**
* Docker / Docker Compose  
* Nginx reverse proxy  
* ModSecurity (WAF) if enabled  
* Vault for secrets (if enabled)  
* Prometheus + Grafana (metrics)  
* ELK (centralized logs)  

---

## 🚀 Local Run (Quickstart)

**Prerequisites**
* Docker + Docker Compose  
* Make (recommended)  

**Typical commands**
* Copy environment template: `cp .env.example .env`  
* Start stack: `make up`  
* Stop stack: `make down`  
* Reset database (dev only): `make reset`  

> Note: keep this section aligned with the actual Make targets in the repository.

---

## 🔐 Environment and Secrets

**Rules**
* Never commit `.env`  
* Keep `.env.example` up to date (required keys, no secret values)  
* Prefer Vault for real secrets when enabled  

**Common variables (examples)**
* Frontend/backend ports  
* JWT/session secret (or Vault-injected)  
* OAuth credentials (if used)  
* DB settings (SQLite path or Postgres URL)  

---

## 🛡️ Security Notes

**Reverse proxy (Nginx)**
* Single entrypoint for the stack  
* TLS termination (HTTPS) when enabled  
* Routes traffic to frontend and backend services  

**WAF (Nginx + ModSecurity)**  
Purpose: block common attacks (SQLi/XSS/malicious patterns) before they reach the backend.

Quick test checklist:
* Should be blocked: obvious SQLi and XSS payloads  
* Should be allowed: valid JSON API calls and authenticated flows  

**Vault (Secrets) — if enabled**  
Store things like:
* JWT signing keys  
* DB credentials (Postgres)  
* API keys (if any)  

Dev-friendly strategy:
* Secrets injected at container start  
* No secret values stored in git history  

---

## 📈 Observability

**Metrics (Prometheus + Grafana)**  
Recommended dashboards:
* request count / RPS  
* 4xx/5xx ratio  
* p95 latency  
* container CPU/memory  

Suggested alerts:
* service down  
* high 5xx ratio  
* latency above threshold  

**Logs (ELK)**  
Recommended JSON log fields:
* `timestamp`, `level`, `service`  
* `route`, `status`, `duration_ms`  
* `request_id` (or correlation id)  

---

## ✅ Testing Approach

Minimum:
* API smoke tests: auth + challenge flow  
* sanity checks: health endpoints, basic pages  
* security sanity: WAF behavior (if enabled)  

Goal:
* fast, reproducible tests runnable locally  
