# Vow
 
**The social network for humans. Real people. Private by design.**
 
Vow is a privacy-first social network: every account is run by a real person, user data is encrypted and never sold or shared, and nothing anyone posts is used to train AI. It's being built in the open as a web application, one phase at a time.
 
> **Status:** pre-alpha. Phase 1 (Foundations) in progress. Nothing here is ready for real users yet.
 
<!-- After CI is set up (ticket P1-09), replace <you> and uncomment:
[![CI](https://github.com/<you>/vow/actions/workflows/ci.yml/badge.svg)](https://github.com/<you>/vow/actions/workflows/ci.yml)
-->
 
---
 
## Our vows
 
1. **Only humans.** Every account is run by a real person. Bots aren't allowed.
2. **Your private life stays private.** Chats, posts and profiles are encrypted and visible only to the people you choose.
3. **You decide who sees what.** Every post goes to the Audiences you pick.
4. **We never sell or share your data.** No ads, no trackers, no data brokers.
5. **We never use your content to train AI.**
6. **If the law makes us hand over your data, we tell you**, first whenever we can, and otherwise as soon as the law allows.
7. **Delete means deleted.** Deleting your account destroys its encryption key.
 
> Vow encrypts all user data with platform-managed keys. It does **not** use end-to-end encryption, and never claims to. See [`docs/DESIGN_DOC.md`](docs/DESIGN_DOC.md) §4.
 
---
 
## Planned features
 
| Area | Features |
|---|---|
| Accounts | Email sign-up, passkeys, password + mandatory 2FA, session management |
| Privacy tiers | **Public** (searchable), **Private** (found by exact nickname), **Hidden** (undetectable; blind requests only) |
| Sharing | Audiences: every friend is placed in at least one, and every post goes only to the Audiences you pick |
| Social | Profiles, posts with images, comments, reactions, chronological feed |
| Chat | Real-time 1:1 and group chat, attachments, disappearing messages, chat lock |
| Humans only | Risk-based challenges, rate limits, activity-based bot detection, fair enforcement with appeals |
| Trust & safety | Reporting, moderation with audited access, child-safety media matching, transparent legal-request process |
 
---
 
## Architecture
 
```text
Browser (React + TypeScript)
        │  HTTPS: REST + WebSocket
        ▼
Reverse proxy (TLS, security headers)
        │
        ▼
Go modular monolith ── accounts · discovery · graph · posts · chat · media
        │               integrity · safety · legal · crypto · jobs
        ├── PostgreSQL       (data, job queue)
        ├── Redis            (sessions, rate limits, cache, pub/sub)
        ├── S3-compatible    (encrypted media)
        └── Key service      (local key → Vault Transit / cloud KMS)
```
 
All user content is protected with **envelope encryption**: a per-object data key, wrapped by a per-user key, wrapped by a key-encryption key held in a separate key service. One authorization check (`canView`) guards every read. Full details are in [`docs/DESIGN_DOC.md`](docs/DESIGN_DOC.md).
 
## Tech stack
 
| Layer | Tools |
|---|---|
| Backend | Go, `chi`, `pgx`, `sqlc`, `golang-migrate`, `slog` |
| Frontend | React, TypeScript, Vite, React Router, TanStack Query |
| Data | PostgreSQL, Redis, MinIO (S3-compatible) |
| API | OpenAPI 3 (contract-first; server and client generated) |
| Testing | Go `testing`, testcontainers-go, `rapid`, Vitest, Playwright, k6, OWASP ZAP |
| Delivery | Docker Compose, Caddy, GitHub Actions |
| Observability | OpenTelemetry, Prometheus, Grafana |
 
---
 
## Getting started
 
> These steps describe the target setup from Phase 1 of the delivery plan. They become true as tickets P1-01 to P1-07 land.
 
**Prerequisites:** Go (latest stable), Node.js (LTS), Docker with Compose, `make`.
 
```bash
git clone https://github.com/<you>/vow.git
cd vow
 
make up        # start PostgreSQL, Redis, MinIO and Mailpit
make migrate   # apply database migrations
make dev       # run the API and the web client with hot reload
```
 
| Service | URL |
|---|---|
| Web client | http://localhost:5173 |
| API health | http://localhost:8080/v1/healthz |
| Local email inbox (Mailpit) | http://localhost:8025 |
| MinIO console | http://localhost:9001 |
 
**Other commands**
 
```bash
make test      # unit + integration tests
make e2e       # Playwright end-to-end tests
make lint      # Go and TypeScript linters
make down      # stop local services
make reset     # stop services and delete local data
```
 
---
 
## Repository layout
 
```text
vow/
├── api/          Go backend (cmd/, internal/, migrations/, queries/, openapi.yaml)
├── web/          React + TypeScript client
├── deploy/       Compose files, Caddyfile, server bootstrap scripts
├── load/         k6 load tests
├── tools/        storage scanner, bot simulation harness
└── docs/         product, design and delivery docs, ADRs, devlog
```
 
## Documentation
 
| Document | What's in it |
|---|---|
| [`docs/PRD.md`](docs/PRD.md) | Product requirements: vows, users, features, policies, roadmap |
| [`docs/DESIGN_DOC.md`](docs/DESIGN_DOC.md) | Technical design: architecture, security, data model, scaling path |
| [`docs/DELIVERY_PLAN.md`](docs/DELIVERY_PLAN.md) | Step-by-step build plan: phases, tickets, concepts, tests |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Decision log |
| [`docs/CHANGELOG.md`](docs/CHANGELOG.md) | Document change history |
| `docs/adr/` | Architecture decision records |
 
---
 
## Roadmap
 
- [ ] **P1** Foundations: skeleton, CI, first deployment
- [ ] **P2** Accounts and security: sign-up, 2FA, passkeys, sessions
- [ ] **P3** Encryption, profiles and privacy tiers
- [ ] **P4** Friends and Audiences
- [ ] **P5** Posts and feed: *first private demo*
- [ ] **P6** Real-time chat
- [ ] **P7** Humans-only protection
- [ ] **P8** Trust, safety and legal
- [ ] **P9** Hardening and performance
- [ ] **P10** Scale-out
- [ ] **P11** Beta launch
 
Native mobile apps come later, if the web product proves its value.
 
---
 
## Security
 
Please **don't** open public issues for security problems. Report them privately through GitHub's **Security → Report a vulnerability**, or email `[security contact]`. A `SECURITY.md` with the full policy will be added in Phase 1.
 
## Contributing
 
Vow is currently a solo project. Issues with ideas and feedback are welcome; pull requests may be considered later.
 
## License
 
[To be decided.] Until a license is added, all rights are reserved.
 