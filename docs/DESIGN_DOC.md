# Vow: Technical Design Document

| | |
|---|---|
| Document | Technical Design Document |
| Version | 0.4 (draft for sponsor review) |
| Date | 2026-12-16 |
| Prepared by | Matt V Hamilton, Founder |
| Companion document | `PRD.md` (requirement IDs referenced throughout) |
| Confidentiality | Confidential. Shared with prospective sponsors only |

---

## 1. Overview

This document describes how Vow's web application is built to keep its vows: humans only, private by design, no data sharing, and honest handling of legal requests. It covers the architecture, security and key management, the authorization model, chat, privacy tiers, humans-only protection, the legal-request process, the data model, and the path from a single server to a horizontally scaled system.

### 1.1 Design goals

1. **Privacy as a correctness property.** Every read of user content passes one authorization check. No storage layer, backup or log holds plaintext content.
2. **Hidden accounts leak nothing.** No response, error or timing reveals whether a Hidden account exists.
3. **Humans only, built in.** Bot defenses sit in the request path from the first release.
4. **Simple first, then scale.** Each capability ships in its simplest correct form behind a stable interface, so it can be upgraded later (for example from a local key to a managed key service, or from one server to many) without rewriting callers.
5. **Operable by a small team.** A modular monolith, automated tests and automated deployments.

### 1.2 Scope

In scope: the web application (browser client and backend). Native mobile apps reuse the same API later.

---

## 2. Architecture

```mermaid
flowchart TB
    subgraph Browser
        SPA["Web client<br/>React + TypeScript"]
    end

    SPA -->|"HTTPS (TLS 1.3)<br/>REST + WebSocket"| EDGE["Reverse proxy / CDN<br/>TLS, security headers, bot challenge"]

    subgraph Backend["Backend: Go modular monolith"]
        API[HTTP API + WebSocket gateway]
        AUTH[Accounts & sessions]
        DISC[Discovery & requests]
        GRAPH[Friends & Audiences]
        POSTS[Posts & feed]
        CHAT[Chat]
        MEDIA[Media pipeline]
        INT[Integrity: bot defense]
        TNS[Trust & safety]
        LEGAL[Legal requests & notices]
        CRYPTO[Crypto module<br/>envelope encryption]
        JOBS[Background jobs]
    end

    EDGE --> API
    API --> AUTH & DISC & GRAPH & POSTS & CHAT & MEDIA & INT & TNS & LEGAL
    POSTS & CHAT & MEDIA & AUTH & GRAPH --> CRYPTO
    CRYPTO --> KMS[("Key service<br/>local KEK → Vault Transit / cloud KMS")]
    Backend --> PG[("PostgreSQL")]
    Backend --> RD[("Redis<br/>sessions, rate limits, cache, pub/sub")]
    MEDIA --> S3[("Object storage<br/>S3-compatible, encrypted objects")]
    JOBS --> PG
    API -.-> PUSH[Web Push service]
```

**Modules, not microservices.** Each box in the backend is a Go package with its own interface and tables. Modules call each other only through those interfaces, and an automated architecture test enforces this. A module can later be split into its own service without changing its callers.

---

## 3. Technology choices

| Layer | Choice | Rationale |
|---|---|---|
| Backend language | **Go** | Fast, simple concurrency (real-time chat), small deployable binaries, strong standard library for HTTP and crypto |
| HTTP routing | `net/http` + `chi` | Standard-library compatible, minimal magic |
| Database access | **PostgreSQL** + `pgx` + `sqlc` | Relational integrity for social graphs; type-safe SQL without a heavy ORM |
| Migrations | `golang-migrate` | Versioned, reversible schema changes |
| Cache, rate limits, pub/sub | **Redis** | One proven tool for several low-latency needs |
| Object storage | S3-compatible (MinIO locally) | Standard API, cheap, scales independently |
| Key management | Envelope encryption; KEK in **HashiCorp Vault Transit** or a cloud KMS (local key in development) | Keys never stored next to data; rotation and audit built in |
| Web client | **React + TypeScript + Vite**, TanStack Query, React Router | Mature ecosystem; typed API client generated from the OpenAPI spec |
| API contract | **OpenAPI 3** | Single source of truth for server and client |
| Real-time | WebSocket (`coder/websocket`) | Bidirectional, low latency, works through standard proxies |
| Testing | Go `testing` + testcontainers, Vitest, **Playwright**, k6, OWASP ZAP | Unit to end-to-end, load and security scanning |
| Observability | OpenTelemetry, Prometheus, Grafana, structured logs (`slog`) | Vendor-neutral |
| Delivery | Docker, GitHub Actions; Caddy reverse proxy (automatic TLS) | Simple single-server start, path to orchestration |

---

## 4. Security architecture

### 4.1 Authentication and sessions (ACC-1 to ACC-4)

| Control | Design |
|---|---|
| Passwords | Hashed with **Argon2id** (memory-hard), parameters tuned to about 250 ms on the server; breached-password check against a k-anonymity range API |
| Two-factor | TOTP (RFC 6238) required for password accounts; recovery codes hashed like passwords |
| Passkeys | WebAuthn (FIDO2) registration and login; recommended default |
| Sessions | Random 256-bit session IDs stored **server-side** (hashed) in PostgreSQL, cached in Redis; delivered as a `__Host-` cookie that is `HttpOnly`, `Secure` and `SameSite=Lax`; idle timeout 7 days, absolute 30 days; rotated on login and privilege change |
| CSRF | Same-site cookies, plus a per-session CSRF token required on every state-changing request; `Origin` header checked |
| Account enumeration | Signup, login and password-reset responses are identical whether or not the account exists |
| Re-authentication | Sensitive actions (opening a locked chat, changing security settings, deleting the account) require a fresh passkey or password check, valid for 5 minutes |

### 4.2 Encryption and key management (PRD §9.1)

All user content (chats, posts, comments, profile fields, media) is encrypted with **envelope encryption**:

```mermaid
flowchart TD
    KEK["Key-encryption key (KEK)<br/>held by the key service; never leaves it"] -->|wraps| UK["Per-user key (UK)<br/>stored only in wrapped form"]
    UK -->|wraps| DEK["Per-object data key (DEK)<br/>one per message, post, comment, file"]
    DEK -->|"AES-256-GCM"| CT["Ciphertext in PostgreSQL / object storage"]
```

- **Write path:** generate a random DEK, encrypt the object with AES-256-GCM (object ID bound as associated data), wrap the DEK with the owner's UK, and store the ciphertext, wrapped DEK and key version.
- **Read path:** the authorization check (section 5) must pass first. The UK is then unwrapped by the key service (cached in memory for at most 5 minutes), the DEK unwrapped, and the object decrypted.
- **Crypto-shredding:** deleting an account destroys its UK, making all its content unreadable at once, including copies in backups. Disappearing messages destroy their individual DEKs at expiry.
- **Rotation:** UKs rotate yearly, with DEKs re-wrapped lazily on access. The KEK rotates per key-service policy. Old versions stay for decryption only.
- **Key service stages:** development uses a local KEK loaded from a protected file. Production uses Vault Transit or a cloud KMS, so the KEK never exists in application memory. Moving between them only changes the `KeyService` interface implementation.

**No end-to-end encryption.** Vow's servers can decrypt content when authorized. That is a deliberate design decision. The protections are encryption at rest, per-user keys, strict authorization, audited access and two-person control of the KEK.

### 4.3 Staff access and audit (PRD §9.2)

- The crypto module refuses to decrypt for anyone other than an authorized reader (section 5) **unless** the call carries a case reference to an open Trust & Safety report or an approved legal case.
- Each such decryption writes an entry to an append-only `audit_log` (database role with insert-only rights), which is reviewed monthly.
- Administrative access to the key service requires two people.

### 4.4 Web application security controls

| Area | Control |
|---|---|
| Transport | HTTPS only, HSTS with preload, TLS 1.3 |
| Content Security Policy | Strict CSP with nonces; no inline scripts; no third-party scripts (no analytics or trackers) |
| Other headers | `X-Content-Type-Options`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, `frame-ancestors 'none'` |
| Input handling | Validated at the API boundary against the OpenAPI schema; output encoding in React; rich text sanitized server-side |
| SQL | Parameterized queries only (`sqlc`) |
| Uploads | Type sniffing, size limits, image re-encoding (removes metadata and hidden payloads), served from a separate origin |
| Secrets | Never in code; environment-injected, rotated |
| Dependencies | Automated vulnerability and license scanning in CI |
| Logging | Scrubbed of content, emails, nicknames and tokens; IPs kept for at most 30 days |
| Verification | OWASP ASVS Level 2 as the target; automated ZAP scans in CI; external review before beta |

---

## 5. Authorization model

One function decides visibility everywhere (posts, comments, reactions, media, profiles):

```text
canView(viewer, post) =
     viewer == post.author
  OR (post.visibility == PUBLIC    AND author.tier == PUBLIC  AND NOT blocked(author, viewer))
  OR (post.visibility == FRIENDS   AND isFriend(author, viewer) AND NOT blocked(author, viewer))
  OR (post.visibility == AUDIENCES AND viewer ∈ ⋃ members(post.audiences) AND NOT blocked(author, viewer))
```

- **Checked on every read.** Caches and feed timelines are only hints; each item is re-checked before it's returned. So removing someone from an Audience takes effect immediately for past posts too (AUD-4).
- **Audience privacy:** Audience names and members are returned only to their owner (AUD-3).
- **Required Audience on friendship:** the send and accept endpoints reject a request without at least one Audience (SOC-1). Each side's choice is stored on its own edge (AUD-8).
- **Verification:** a property-based test suite generates combinations of tier, visibility, Audience membership, friendship and blocks, and compares `canView` against a simple reference model.

---

## 6. Chat

### 6.1 Real-time delivery

```mermaid
sequenceDiagram
    participant A as Sender (browser)
    participant G as WebSocket gateway
    participant C as Chat module
    participant DB as PostgreSQL
    participant PS as Redis pub/sub
    participant B as Recipient (browser)

    A->>G: send {chat_id, client_msg_id, body}
    G->>C: authorize (member? not blocked? rate limit?)
    C->>C: encrypt body with new DEK (owner: sender's UK)
    C->>DB: insert message (idempotent on client_msg_id)
    C->>PS: publish chat_id event
    PS-->>G: event (any gateway instance)
    G-->>B: deliver (decrypted for authorized member)
    G-->>A: ack {server_msg_id, seq}
```

- **Ordering:** each chat has a monotonically increasing sequence number, assigned in the same transaction as the insert.
- **Idempotency:** clients send a `client_msg_id`, so retries never duplicate messages.
- **Offline and reconnect:** clients resume from the last sequence number they received.
- **Scaling:** stage 1 uses an in-process hub on one server. In stage 2, Redis pub/sub fans events out across gateway instances (section 12).
- **WebSocket security:** the session cookie is checked on upgrade, the `Origin` header is checked, per-connection rate limits apply, and the message size is capped.

### 6.2 Message requests (MSG-3, MSG-4)

Messages from non-friends are allowed only to Public accounts. They create a chat in `request` state, which the recipient sees under Message Requests. The sender may send one message until the request is accepted, and the Integrity module counts requests per sender.

### 6.3 Chat lock (MSG-7, MSG-8)

- Locking is an **access control**, not encryption. A locked chat is flagged in the user's own `chat_member` row.
- Locked chats are excluded from chat-list and search responses. Their messages are returned only when the session holds a re-authentication grant newer than 5 minutes (passkey or password check).
- Notifications for locked chats contain no sender and no preview. Other participants can't see the lock.

### 6.4 Disappearing messages (MSG-6)

- The timer is a chat setting. Each message stores `expires_at`: the timer counted from first read, or from send for unread messages, capped at 30 days.
- A background job destroys expired messages' DEKs (crypto-shred) and then deletes the rows. Expired messages are never returned, even before the job runs.

---

## 7. Privacy tiers and discovery (ACC-6, SOC-3 to SOC-12)

### 7.1 Nickname namespaces

| Tier | Nickname | In search | Exact lookup | Requests |
|---|---|---|---|---|
| Public | `name` (user-chosen, unique) | Yes | Profile preview | Anyone |
| Private | `name` (user-chosen, unique) | No | Minimal stub | Anyone; owner approves |
| Hidden | `name.NNNN` (suffix **assigned by server**) | No | Always "not found" | Blind only |

Hidden nicknames live in a separate namespace with server-assigned suffixes, so no registration attempt can reveal a Hidden account.

### 7.2 Uniform lookup

- Hidden, non-existent and blocked-by-target lookups return an identical `404` with an identical body size.
- All outcomes run the same code path, and responses are held to a fixed minimum latency (about 150 ms) with jitter.
- A CI test compares response-time distributions across outcomes; the target is within ±10 ms at p50 and p95.

### 7.3 Blind requests

```mermaid
sequenceDiagram
    participant R as Requester
    participant API as Discovery API
    participant Q as Job queue
    participant W as Resolver job
    participant H as Target

    R->>API: POST /requests {nickname, audience_ids}
    API->>Q: enqueue (constant work)
    API-->>R: 202 "Request sent" (always)
    W->>W: resolve nickname
    alt target exists and accepts requests
        W->>H: add to request inbox
    else missing, blocked or limited
        W->>W: store identical "phantom" record
    end
    Note over R: Outbox shows "Pending" either way. Expires after 30 days
```

Rate limits are applied before the job is queued and count every request the same way, so even a rate-limit response reveals nothing.

### 7.4 Side channels closed

Hidden accounts are filtered out of mentions, autocomplete, mutual-friend lists and suggestions for non-friends. Their comments and reactions are shown only to their own friends, and counts exclude them for everyone else. No error message anywhere distinguishes "doesn't exist" from "not allowed."

---

## 8. Humans-only protection (BOT-1 to BOT-14)

Web browsers offer no hardware device attestation, so Vow layers server-side defenses:

```mermaid
flowchart LR
    subgraph Prevent
        P1[Risk-based challenge<br/>Turnstile / Private Access Tokens]
        P2[Verified email<br/>disposable blocklist]
        P3[Rate limits<br/>account / network / action]
        P4[New-account limits<br/>first 14 days]
    end
    subgraph Detect
        D1[Activity signals<br/>metadata only]
        D2[Feature windows<br/>Redis]
        D3[Rules engine<br/>score + reason codes]
        D4[Graph detection<br/>coordinated clusters]
        D5[User reports]
    end
    subgraph Act
        A1[Step-up challenge]
        A2[Enforcement ladder]
        A3[Human review]
        A4[Removal cascade]
        A5[Appeals]
    end
    Prevent --> Detect --> Act
    A5 -->|overturned| D3
```

| Component | Design |
|---|---|
| Signals | Events emitted by modules: signup, login, request, post, message, reaction. They carry actor, hashed target, timestamp, network prefix, user-agent family and size class, **never content** |
| Features | Rolling windows such as actions per minute, distinct new targets per hour, request acceptance rate, session regularity, and accounts per network prefix |
| Rules | Declarative rules (CEL expressions) loaded from configuration and changeable without a deploy; output a risk score from 0 to 100 plus reason codes |
| Ladder | 40–59: soft limits · 60–74: step-up challenge · 75–89: read-only plus review · 90+: suspend plus review, then remove |
| Safeguards | Suspensions need human approval in MVP; appeals are reviewed within 72 h; patterns from accessibility tools are excluded from timing rules |
| Retention | Raw events 30 days; derived features 90 days (pseudonymized); enforcement records kept for the life of the account plus 1 year |

---

## 9. Media pipeline (PST-1, PST-7, MSG-5, TNS-3)

1. The client requests an upload slot (size and type checked) and uploads to the backend.
2. The backend sniffs the content type, re-encodes images (which strips location and camera metadata) and generates thumbnails.
3. The original is hash-matched against known child sexual abuse material through a dedicated vendor (vendor to be selected; access requires an application, so it starts early). Matches are blocked and escalated per the legal workflow.
4. Each file is encrypted with its own DEK and stored in object storage.
5. Media is served through a decrypting media endpoint on a separate origin. It runs `canView` first and returns short-lived signed URLs, so files are never publicly addressable.

---

## 10. Legal requests and user notification (LEG-1 to LEG-10)

```mermaid
flowchart TD
    R[Request via legal intake only] --> V{Valid legal process?<br/>counsel review}
    V -->|no| X[Reject and log]
    V -->|overbroad| N[Narrow or challenge] --> V
    V -->|yes| E{Emergency:<br/>imminent risk to life?}
    E -->|yes| ED[Disclose minimum now] --> EN[Notify user afterwards]
    E -->|no| C{Mandated child-safety report?}
    C -->|yes| CR[Report as required, no notice]
    C -->|no| G{Court or statute forbids notice?}
    G -->|no| UN[Notify user first, then disclose minimum]
    G -->|yes| GD[Disclose minimum] --> T[Track order expiry] --> TN[Notify user when it lifts]
```

| Part | Design |
|---|---|
| Case system | `legal_cases`, `legal_case_accounts` and `legal_notices` tables, readable only by the legal role; every action is audited |
| Export | Limited to the accounts, data categories and dates counsel approved; decryption goes through the crypto module with the case reference |
| Notices | In-app plus email; a daily job sends delayed notices within 7 days of a non-disclosure order expiring; orders with no end date are reviewed every 90 days |
| Reporting | Counts feed the 6-monthly transparency report |

---

## 11. Data model (PostgreSQL, simplified)

🔐 = encrypted with a per-object data key (envelope encryption).

```text
users             (id, tier, status, created_at, deletion_scheduled_at)
credentials       (user_id, kind[password|totp|passkey|recovery], secret_hash_or_pubkey, created_at)
sessions          (id_hash, user_id, created_at, last_seen_at, reauth_at, revoked_at)
nicknames         (nickname, user_id, namespace[plain|hidden], suffix, released_at)
user_keys         (user_id, wrapped_uk, uk_version, destroyed_at)
profiles          (user_id, display_name🔐, bio🔐, avatar_media_id, field_visibility)

friend_requests   (id, from_user, target_nickname, resolved_user, is_phantom, from_audience_ids, status, expires_at)
friendships       (owner_id, friend_id, created_at)                 -- one row per side
audiences         (id, owner_id, name🔐)
audience_members  (audience_id, member_id)
blocks            (blocker_id, blocked_id, kind[block|mute|restrict])

posts             (id, author_id, visibility, body🔐, wrapped_dek, key_version, created_at, deleted_at)
post_audiences    (post_id, audience_id)
comments          (id, post_id, author_id, body🔐, wrapped_dek, created_at, deleted_at)
reactions         (post_id, user_id, kind, created_at)
media             (id, owner_id, object_key, wrapped_dek, mime, bytes, sha256, created_at)

chats             (id, kind[direct|group], state[active|request], disappearing_seconds, created_at)
chat_members      (chat_id, user_id, role[admin|member], locked, last_read_seq, joined_at)
messages          (id, chat_id, seq, sender_id, body🔐, wrapped_dek, client_msg_id, expires_at, created_at)

integrity_events  (id, actor_id, kind, target_hash, net_prefix, ua_family, created_at)   -- 30 days
integrity_scores  (user_id, score, reason_codes, updated_at)
integrity_actions (id, user_id, action, reason_codes, actor[auto|human], created_at, reverted_at)
appeals           (id, action_id, statement🔐, status, reviewer_id, decided_at)
reports           (id, reporter_id, target_type, target_id, reason, status, created_at)
legal_cases       (id, jurisdiction, authority, process_type, scope🔐, status, decision, disclosed_at)
legal_notices     (id, case_id, user_id, state, ndo_expires_at, sent_at)
audit_log         (id, actor_id, action, object_ref, case_ref, created_at)               -- insert-only
jobs              (id, kind, payload, run_at, attempts, locked_until)                    -- stage-1 queue
```

---

## 12. Scalability path

Every capability has an interface that stays fixed while its implementation is upgraded:

| Capability | Stage 1: single server | Stage 2: growing | Stage 3: scaled |
|---|---|---|---|
| Deployment | One VPS, Docker Compose, Caddy | CI/CD, managed PostgreSQL, blue-green deploys | Container orchestration, multiple regions if needed |
| Key service | Local KEK (development only) | Vault Transit | Cloud KMS/HSM, automated rotation |
| Feed | SQL query on read | Redis cache per user | Fan-out-on-write timelines; fan-out-on-read for large accounts |
| Search | PostgreSQL trigram index | PostgreSQL full-text search | Dedicated search cluster (Public tier only) |
| Real-time | In-process hub | Redis pub/sub across instances | Dedicated gateway tier, sticky sessions |
| Background jobs | PostgreSQL queue (`SELECT … FOR UPDATE SKIP LOCKED`) | Separate worker process | Message broker (NATS JetStream) |
| Rate limits | In-memory token bucket | Redis token bucket (shared) | Edge rate limiting plus Redis |
| Media | Local disk / MinIO | S3 + CDN for encrypted blobs | Separate media service |
| Read scaling | Indexes, query tuning | Connection pooling (PgBouncer), read replica | Partitioning by user ID |

**Capacity targets:** 100k daily active users on stage 2 infrastructure, with feed p95 under 1.5 s and message delivery p95 under 500 ms, verified by load tests before beta.

---

## 13. Reliability and observability

- **SLOs:** 99.9% monthly availability for the API, 99.95% for chat delivery.
- **Telemetry:** OpenTelemetry traces across HTTP, database and Redis calls; RED metrics (rate, errors, duration) per endpoint; dashboards and alerts per SLO.
- **Backups:** daily encrypted PostgreSQL backups plus point-in-time recovery; restores tested monthly. Backups contain only ciphertext and wrapped keys.
- **Incidents:** runbooks for the top failure modes and a blameless postmortem for each incident.

---

## 14. Threat model (summary)

| Threat | Mitigation | Residual risk |
|---|---|---|
| Database or backup theft | Envelope encryption; KEK held in a separate key service | Metadata (graph, timestamps) |
| Application server compromise | Least-privilege service accounts; key-service access logging and rate limits; short key caching | Attacker with live server access can decrypt while present |
| Insider misuse | Case-bound decryption, append-only audit log, monthly review, two-person key control | Collusion |
| Account takeover | Passkeys, mandatory 2FA, breached-password checks, session revocation, re-authentication for sensitive actions | Phishing of non-passkey users |
| Web attacks (XSS, CSRF, injection) | Strict CSP, CSRF tokens, same-site cookies, parameterized SQL, schema validation | Low |
| Hidden-account enumeration | Separate namespace, uniform responses, async blind requests, timing floor, side-channel rules | Social engineering of friends |
| Bot farms | Layered prevention, detection, enforcement | Human-operated click farms (partly addressed by graph detection) |
| Scraping | No public API, rate limits, edge bot management | Determined scraping of public posts |
| Legal overreach | Counsel review, minimum disclosure, user notice, transparency report | Valid orders are complied with |

---

## 15. Testing strategy

| Layer | What it proves | Tools |
|---|---|---|
| Unit | Functions and modules | Go `testing`, Vitest |
| Integration | Modules with real PostgreSQL, Redis and object storage | testcontainers |
| Contract | API matches the OpenAPI spec | Schemathesis |
| End-to-end | Real user flows in browsers | Playwright |
| **Authorization matrix** | `canView` is correct for every combination | Property-based tests |
| **Hidden-tier leak suite** | Identical status, body, size and timing across outcomes | Custom suite |
| **Storage scan** | No plaintext content in the database, objects, backups or logs | Custom canary scanner |
| **Bot simulation** | Detection rate and false positives, including accessibility-tool users | Custom traffic harness |
| Security | Known vulnerabilities and misconfigurations | ZAP, dependency scanning, external review |
| Performance | Latency and throughput targets | k6 |

---

## 16. Future extensions

- **Native mobile apps** on the same API, adding mobile device-integrity checks for bot defense.
- Stories, short video (server-side transcoding), communities, voice and video calls.
- Optional verified-human badge through a vendor that keeps no data.
- Decoy account, redesigned as an access-only feature.

---

## 17. Open technical questions

| Question | Needed by |
|---|---|
| Choice of child-safety hash-matching vendor | Before media features go live |
| Vault Transit (self-hosted) vs. cloud KMS for production | Before beta |
| Hosting region and provider (data residency) | Before beta |
| Private Access Tokens browser coverage vs. fallback challenge | Before humans-only v1 |
