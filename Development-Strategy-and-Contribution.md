### ⚙️ Development Strategy (CI/CD)

We keep the process lightweight but professional: stable main branch, clear PR rules, and reproducible builds.

---

### ✅ 1) Continuous Integration (CI)

CI runs on Pull Requests and should include:

* lint/format checks (frontend + backend)
* unit tests (when available)
* Docker build
* Compose smoke test (bring the stack up + check health)

Rules:

* CI must pass before merge
* no direct pushes to `main`

---

### 🚀 2) Continuous Deployment (CD)

Deployment is optional depending on the environment.

If enabled, CD typically:

* builds and tags Docker images
* pushes images to a registry
* deploys to staging/production
* runs migrations + seed in a controlled step

---

### 📝 3) Documentation

Docs are part of the deliverable:

* keep README and Wiki aligned with the current state
* add short runbooks when introducing infra (WAF, Vault, ELK, alerts)

---

### 🤝 Contribution Rules

**Branch strategy**

* `main`: stable / demo-ready
* `develop`: integration branch
* feature branches:
  * `feat/<topic>`
  * `fix/<topic>`
  * `chore/<topic>`
  * `docs/<topic>`

**Pull Requests**

* at least 1 reviewer
* PR must include:
  * what changed
  * how to test
  * screenshots (UI changes)
* prefer squash merge to keep history readable

**Commit convention (examples)**

* `feat(challenges): add join flow`
* `feat(gamification): add XP transactions`
* `fix(auth): validate payload`
* `docs(wiki): update setup`

---

### 👥 Team Responsibility Principle

Everyone should be able to explain:

* what they implemented
* how it works (data flow + edge cases)
* how to test it quickly
* known limitations (MVP boundaries)
