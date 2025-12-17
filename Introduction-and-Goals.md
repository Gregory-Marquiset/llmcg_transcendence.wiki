## 🌟 Introduction

**ft_transcendence (December 2025 edition)** is a full-stack web application built as part of the 42 curriculum.

The goal is to provide a **gamified experience of the 42 cursus**:
students can challenge each other, validate outcomes, track progress, and earn rewards through a clear progression loop (XP, levels, badges, streaks), all reinforced by leaderboards.

---

## 🎯 Goals

### 1) Main goal
Deliver a working platform where users can:
- Sign up / log in and manage a profile
- Create and join **student challenges**
- Validate results and keep history
- Earn **XP, levels, badges, streaks**
- Compete through **leaderboards** (global and/or per category)

### 2) Secondary goals
- Provide a clean and maintainable full-stack architecture
- Ensure a reproducible setup (Docker/Compose) and clear documentation
- Build a solid baseline in:
  - security (HTTPS, WAF, secrets hygiene)
  - reliability (health checks, backups/runbooks)
  - observability (metrics + logs)

### 3) MVP scope & non-goals
To keep the scope realistic for evaluation, MVP typically does **not** include:
- payments/subscriptions
- complex moderation workflows
- public indexing/SEO of user profiles
- production-grade horizontal scaling (multi-node)

---

## ✅ Expected demo outcomes

During evaluation, we should be able to demonstrate:
- The app runs in **Chrome stable** with **no console errors**
- A full “challenge loop”: create → join → validate → history
- A visible progression system (XP/levels/badges/streaks)
- Leaderboards behaving consistently
- A secure baseline (no secrets in git, proper validation, WAF enabled if part of the build)
- Observability available (dashboards + logs) if implemented in our stack
