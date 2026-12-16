# Vow: Product Requirements Document

**The social network for humans. Real people. Private by design.**

| | |
|---|---|
| Document | Product Requirements Document (PRD) |
| Version | 0.4 (draft for sponsor review) |
| Date | 2026-12-16 |
| Prepared by | [Founder name], Founder |
| Status | Pre-build. Requirements and architecture defined; implementation starting with the web application |
| Companion document | `DESIGN_DOC.md` (technical design) |
| Confidentiality | Confidential. Shared with prospective sponsors only |

> **Note on the name:** "Vow" is the working name, pending trademark clearance.

---

## 1. Executive summary

AI-generated accounts and content are spreading across social media, and trust in how platforms handle personal data keeps falling. People can no longer be sure who they are talking to, or where their data ends up.

**Vow** is a social network for everyone, built on seven public promises ("our vows"). Every account is run by a real human. User data is encrypted, never sold, never shared with third parties and never used to train AI. Users decide exactly who sees each post. If the law ever compels us to hand over someone's data, we tell them.

The product offers what people expect from a modern social network: profiles, posts, reactions, comments, friends and real-time chat. On top of that it adds controls mainstream platforms don't:

- **Audiences:** every post goes only to the groups of friends the author picks.
- **Three privacy tiers,** including a **Hidden** tier where nobody can even confirm the account exists.
- **Humans-only protection** that prevents, detects and removes bots.
- **Chat lock and disappearing messages.**
- **A transparent legal process** with user notification.

**Approach:** Vow launches as a **web application**, built in stages by its founder. Every capability ships in a simple, tested form first and is then upgraded toward production scale. Native mobile apps follow once the web product proves its value.

---

## 2. Problem

| Problem | What users experience |
|---|---|
| **Bots and AI accounts** | Feeds, comments and inboxes are increasingly filled by automated accounts; users can't tell who is real |
| **Data exploitation** | Personal content and behavior are monetized, shared with partners or used to train AI models |
| **Coarse privacy controls** | "Public vs. friends" is not how real relationships work; "close friends" lists are crude and leak |
| **Opaque legal handling** | Users rarely learn when their data has been handed to authorities |

---

## 3. Mission and our vows

**Mission:** give everyone a social network where people are real, privacy is respected, and promises are kept.

**Vision:** as AI blurs what is real online, Vow is the place where you know you're talking to a human, and where your life stays yours.

### Our vows

The name is the promise. Each vow is backed by product requirements, tests and public reporting.

| # | Vow | What it means | Backed by |
|---|---|---|---|
| 1 | **Only humans.** | Every account is run by a real person. Bots and automated accounts aren't allowed; we actively find and remove them. | §8.8 Humans-only (BOT-*) |
| 2 | **Your private life stays private.** | Chats, posts and profiles are encrypted and visible only to the people you choose. No one at Vow browses your content; we access it only when you report something or a valid legal order requires it, and every access is logged. | §9.1, §9.2 |
| 3 | **You decide who sees what.** | You choose the audience for every post, your privacy tier, and who can find or message you. | §8.3–8.5 |
| 4 | **We never sell or share your data.** | Not with advertisers, data brokers or AI companies. No ads, no trackers. | §9.3 |
| 5 | **We never use your content to train AI.** | Not our models, not anyone else's. | §9.5 |
| 6 | **If the law makes us hand over your data, we tell you.** | First whenever we can, and otherwise as soon as the law allows. | §9.4 |
| 7 | **Delete means deleted.** | When you delete your account, we destroy the key that protects your data; everything is gone within 30 days. | §9.7 |

---

## 4. Market and differentiation

Several products already offer ad-free or privacy-minded social networking:

- **VERO:** an ad-free, algorithm-free social network that lets users choose a privacy level for each post.
- **MeWe:** markets a privacy-first ethos with no targeting.
- **TAPP, Favs, IronCircles:** smaller private-sharing apps for close circles.

| Capability | Mainstream platforms | Privacy-minded social apps | **Vow** |
|---|---|---|---|
| Ad-free, no data sale | No | Mostly yes | **Yes, public vow** |
| Per-post audiences | Limited | Some | **Yes, required on every friendship** |
| Hidden accounts (existence undetectable) | No | No | **Yes** |
| Humans-only as a core feature | No | No | **Yes, measured and reported** |
| No AI training on content | Rarely guaranteed | Varies | **Yes, public vow** |
| Legal-request notification promise | Varies | Varies | **Yes, public vow + transparency report** |

**Positioning:** Vow doesn't compete on being the smallest or most secret network. It competes on being the **most trustworthy mainstream one**: real people, honest privacy, and promises that are published and measured.

---

## 5. Target users

| Persona | Description | Key needs |
|---|---|---|
| **Alex, everyday user** (primary) | 18–55, uses mainstream social apps daily; uneasy about bots, AI fakes and data use | A familiar experience where people are real and data isn't exploited, with no extra effort |
| **Priya, privacy-conscious professional** | Works in tech, health or law | Share life updates without employers or data brokers seeing |
| **Marcus, parent** | Shares family photos | Family-only audiences; no accidental public posts |
| **Lena, creator** | Public presence plus a private life | Public profile and private Audiences; protection from bot harassment |
| **Sam, at-risk user** | Journalist, survivor of abuse or activist | Hidden account, chat lock, disappearing messages |

---

## 6. Product principles

1. **Private by default, public by choice.** New accounts, posts and chats start at the most private sensible setting.
2. **Keep our vows verifiably.** Every vow maps to a requirement, a test and a public report. A vow we can't keep precisely, we don't make.
3. **Honest wording.** We never claim more protection than we provide. Vow does not use end-to-end encryption, and never says it does.
4. **Minimize data.** Collect only what's needed to run the service; delete it on a schedule.
5. **Humans only.** Every account is operated by a person. AI tools may help write content but may not run an account.
6. **Safety without surveillance.** Fight abuse with activity signals, user reports and rate limits, never by mining content.
7. **Simple first, then scale.** Each capability ships in its simplest correct form, fully tested, then upgrades.

---

## 7. Scope, goals and success metrics

### 7.1 Release scope

| Release | Scope |
|---|---|
| **MVP (web)** | Accounts and security, profiles, privacy tiers, friends and Audiences, posts and feed, comments and reactions, real-time chat (1:1 and groups), disappearing messages, chat lock, humans-only protection v1, reporting and moderation, legal-request process |
| **Beta (web)** | Follows, per-field profile privacy, "who can see this" preview, disappearing posts, smarter bot detection, transparency report, performance and scale upgrades |
| **Later** | Native mobile apps, stories, short video, communities, voice and video calls, optional verified-human badge, decoy account (access-only design) |

### 7.2 Goals

| ID | Goal |
|---|---|
| G1 | A complete, usable social core on the web |
| G2 | All user data encrypted at rest with per-user, platform-managed keys; strict, audited staff access |
| G3 | Per-post Audience control; every friend placed in at least one Audience |
| G4 | Three privacy tiers, including a Hidden tier with no existence leaks |
| G5 | Humans-only platform with measurable bot prevalence |
| G6 | No third-party data sharing; transparent legal process with user notification |
| G7 | A codebase and architecture that scale from one server to many without a rewrite |

### 7.3 Non-goals for MVP

Native mobile apps · ads of any kind · algorithmic engagement feeds (MVP is chronological) · public developer API · end-to-end encryption · identity document verification.

### 7.4 Success metrics

| Category | Metric | Beta target (proposed) |
|---|---|---|
| North Star | **Weekly Active Sharers:** users who posted to an Audience or sent a chat message in the week | Tracked from beta |
| Activation | New users who add at least 3 friends within 7 days | ≥ 40% |
| Retention | Day-30 retention | ≥ 25% |
| Humans only | Estimated bot prevalence (sampled human review) | < 0.5% of monthly active users |
| Humans only | Median time from bot account creation to removal | < 24 h |
| Humans only | Humans wrongly restricted (overturned appeals) | < 0.1% of actioned accounts |
| Privacy | Plaintext user content found in storage, backups or logs (automated scans) | 0 |
| Privacy | Hidden-account existence leaks found in testing | 0 open |
| Trust | Legal disclosures without user notice, other than legal exceptions | 0 |
| Reliability | Monthly availability of core features | ≥ 99.9% |
| Performance | Feed load p95 / message delivery p95 | < 1.5 s / < 500 ms |

---

## 8. Functional requirements

Priority: **P0** = MVP, **P1** = beta, **P2** = later.

### 8.1 Accounts and security

| ID | Requirement | Pri |
|---|---|---|
| ACC-1 | Sign up with email; verified by a one-time code. Responses never reveal whether an email is already registered | P0 |
| ACC-2 | Password login (strong hashing) with mandatory two-factor authentication (authenticator app) | P0 |
| ACC-3 | Passkey login (WebAuthn), recommended as the default | P0 |
| ACC-4 | Active sessions list; sign out any session remotely | P0 |
| ACC-5 | Unique nickname; Hidden-tier nicknames get a server-assigned numeric suffix (SOC-6) | P0 |
| ACC-6 | Three privacy tiers, changeable any time (default **Private**): **Public** (searchable), **Private** (found only by exact nickname; requests need approval), **Hidden** (never found; blind requests only) | P0 |
| ACC-7 | Warning when leaving Public: content already seen publicly may have been copied | P0 |
| ACC-8 | Account deletion: the user's key is destroyed immediately (crypto-shredding); all data purged within 30 days | P0 |
| ACC-9 | Full data export | P1 |

### 8.2 Profiles

| ID | Requirement | Pri |
|---|---|---|
| PRO-1 | Display name, avatar, bio, links | P0 |
| PRO-2 | Per-field visibility (Public, Friends, specific Audiences) | P1 |
| PRO-3 | Non-approved viewers of a Private account see only nickname and optional avatar; Hidden accounts show nothing to non-friends | P0 |

### 8.3 Discovery and privacy tiers

| ID | Requirement | Pri |
|---|---|---|
| SOC-3 | Global search returns Public accounts only | P0 |
| SOC-4 | Private accounts found only by exact nickname or invite link | P0 |
| SOC-5 | Lookups are rate-limited and protected against enumeration | P0 |
| SOC-6 | Hidden nicknames have the form `name.NNNN`, with the suffix assigned by the server; registering a name never reveals a Hidden account | P0 |
| SOC-7 | Looking up a Hidden nickname returns exactly the same response, size and timing as a non-existent one | P0 |
| SOC-8 | **Blind requests:** anyone can send a request to any nickname; the answer is always "Request sent"; unanswered requests expire after 30 days | P0 |
| SOC-9 | Hidden accounts never appear in mentions, suggestions or mutual-friend lists for non-friends; their comments are visible only to their own friends | P0 |
| SOC-10 | Invite links and QR codes (single-use or time-limited) | P0 |
| SOC-11 | Block, mute and restrict; a block is invisible to the blocked person | P0 |
| SOC-12 | Hidden users can rotate their nickname suffix | P1 |

### 8.4 Friends and Audiences

| ID | Requirement | Pri |
|---|---|---|
| SOC-1 | Mutual friend requests; **choosing at least one Audience is required** to send or accept | P0 |
| SOC-2 | Follow Public accounts (one-way, public posts only) | P1 |
| AUD-1 | Create, rename, delete Audiences; add or remove friends | P0 |
| AUD-2 | A friend can belong to several Audiences | P0 |
| AUD-3 | Audiences are private to their owner (name and members never shown to others) | P0 |
| AUD-4 | Removing a friend from an Audience removes their access to its posts, past and future, immediately | P0 |
| AUD-5 | Deleting an Audience: owner moves its posts to another Audience or to "Only me" | P0 |
| AUD-6 | Starter Audiences: Close friends, Family, Work, Acquaintances | P0 |
| AUD-7 | Picker preselects the last choice, supports multiple selection and inline creation | P0 |
| AUD-8 | Each side of a friendship chooses independently; the choice is never shown to the other side | P0 |

### 8.5 Posts and feed

| ID | Requirement | Pri |
|---|---|---|
| PST-1 | Posts with text and up to 10 images | P0 |
| PST-2 | Audience per post: Public (Public accounts only), All friends, or one or more Audiences | P0 |
| PST-3 | Authors see the Audience on each post; viewers see an icon, never the Audience's name | P0 |
| PST-4 | Edit and delete posts | P0 |
| PST-5 | Reactions and comments, visible only to people who can see the post | P0 |
| PST-6 | Chronological home feed | P0 |
| PST-7 | Location and camera metadata stripped from images | P0 |
| PST-8 | Change a post's Audience after publishing | P1 |
| PST-9 | "Who can see this?" preview | P1 |
| PST-10 | Disappearing posts | P1 |

### 8.6 Chat

| ID | Requirement | Pri |
|---|---|---|
| MSG-1 | Real-time 1:1 chat between friends | P0 |
| MSG-2 | Group chats up to 100 members, with admins | P0 |
| MSG-3 | People can message strangers' accounts only if those accounts are Public; such messages land in a **Message Requests** inbox, one message until accepted | P0 |
| MSG-4 | Setting: who can message me (Friends / Friends of friends / Anyone, where Anyone applies to Public accounts only) | P0 |
| MSG-5 | Images, files (up to 100 MB) and voice notes | P0 / P1 |
| MSG-6 | **Disappearing messages:** per-chat timer (5 min, 1 h, 1 day, 7 days, 30 days); each message's key is destroyed at expiry; in groups only admins change it; changes are announced | P0 |
| MSG-7 | **Chat lock:** a user can lock chosen chats; locked chats are hidden from the chat list and open only after re-authentication (passkey or password), with no message previews in notifications | P0 |
| MSG-8 | Chat lock re-authentication lasts at most 5 minutes; the lock is personal and invisible to other participants | P0 |
| MSG-9 | Report a message or chat to Trust & Safety | P0 |
| MSG-10 | Read receipts and typing indicators, off by default | P1 |

### 8.7 Notifications

| ID | Requirement | Pri |
|---|---|---|
| NTF-1 | In-app and browser push notifications; none show content or sender for locked chats | P0 |
| NTF-2 | Granular settings and email digests | P1 |

### 8.8 Humans-only protection (core feature)

**Policy:** every account must be run by a person. Scripts, bots and AI agents may not operate an account. People may use AI tools to help write content. Accessibility tools are always allowed.

| ID | Requirement | Pri |
|---|---|---|
| BOT-1 | Risk-based signup challenge: invisible for most people, a privacy-friendly challenge for suspicious signups, a block for clear abuse | P0 |
| BOT-2 | Verified email; disposable-email blocklist | P0 |
| BOT-3 | Rate limits per account and network on signups, requests, lookups, posts, messages and reactions | P0 |
| BOT-4 | Stricter limits for accounts younger than 14 days | P0 |
| BOT-5 | No public API; anti-automation protections on the web client | P0 |
| BOT-6 | Detection uses activity signals only (timing, rates, network, graph shape), **never content** | P0 |
| BOT-7 | Rules engine computes a risk score with reason codes; rules change without a deploy | P0 |
| BOT-8 | "Report as bot" | P0 |
| BOT-9 | Coordinated-behavior (graph) detection | P1 |
| BOT-10 | Machine-learning model on activity signals only, disclosed in the Privacy Policy | P2 |
| BOT-11 | Step-up challenge when risk rises | P0 |
| BOT-12 | Enforcement ladder: warn, then limit, then read-only, then suspend, then remove; every action has a reason code | P0 |
| BOT-13 | Removing a bot also removes its requests, reactions, comments and pending messages | P0 |
| BOT-14 | In-app appeals; human review within 72 hours; suspensions need human approval in MVP | P0 |

### 8.9 Trust and safety

| ID | Requirement | Pri |
|---|---|---|
| TNS-1 | Report users, posts, comments and messages | P0 |
| TNS-2 | Moderation console; every content access is logged with a case number | P0 |
| TNS-3 | Hash-matching of uploaded media (posts and chats) against known child sexual abuse material; mandated reporting | P0 |
| TNS-4 | Minimum age gate (13+ or 16+ by region) | P0 |
| TNS-5 | Safety center with guides | P1 |

---

## 9. Privacy, security and trust policies

These policies are public commitments. They're written into the Terms of Service and Privacy Policy, and failing any of them blocks launch.

### 9.1 Encryption and keys

- All user data is encrypted with **platform-managed keys**: chats, posts, comments, profiles and media.
- Keys are protected by a dedicated key management service. Each user has their own key, and each message, post and file has its own data key.
- Users never create, hold or enter encryption keys or phrases. Account security uses passkeys or a password with two-factor authentication.
- Data is encrypted in transit (TLS 1.3) and at rest.
- **Vow does not offer end-to-end encryption and never claims to.**

### 9.2 Staff access

- By default, no employee can read user content.
- Content can be decrypted for someone other than its owner only for a **user report** (limited to the reported item) or a **valid legal order** reviewed by counsel.
- Every decryption needs a case number, is limited to that case, and is written to a permanent audit log. Access is reviewed monthly.
- Control of the encryption keys always requires two people.

### 9.3 Data sharing

We never sell, rent, trade or share user data with third parties. Data leaves Vow in only three ways:

| Case | Limits |
|---|---|
| **Service providers** (hosting, key management, email delivery) | Only what the service needs; contracts forbid any other use, resale or AI training; listed publicly by name |
| **Legal obligations** | Per §9.4 |
| **User-directed** (exports, content the user shares) | Only what the user chooses |

### 9.4 Legal requests and user notification

| ID | Requirement |
|---|---|
| LEG-1 | We respond only to legally valid process (subpoena, court order, warrant); informal requests are refused |
| LEG-2 | Counsel reviews every request; overbroad or defective requests are narrowed or challenged |
| LEG-3 | Minimum disclosure: only the data, accounts and dates the order requires |
| LEG-4 | Content (chats, posts, profiles, media) is disclosed only under a search warrant or its local equivalent |
| LEG-5 | The user is notified **before** disclosure, with a copy of the request where permitted and time to seek legal advice |
| LEG-6 | If a court order or statute forbids notice, we comply, track its expiry, and notify the user as soon as it lifts; we seek to narrow indefinite orders |
| LEG-7 | In emergencies involving imminent risk of death or serious harm, we may disclose first and notify the user afterwards |
| LEG-8 | Legally mandated child-safety reports are made as required; the reported account is not notified |
| LEG-9 | Every request, decision and notice is logged; a public guide for authorities explains the process |
| LEG-10 | A transparency report every 6 months: requests received, accepted, narrowed, rejected; users notified; notices delayed; bot enforcement |

**Approved user-facing wording:** *"Your chats and posts are encrypted, and only the people you choose can see them. No one at Vow reads them unless you report something or a court orders it, and if a court does, we'll tell you first whenever the law allows."*

### 9.5 AI

- No user content is ever used to train or evaluate AI models.
- Bot detection uses activity data only (never content). This is disclosed, and the data is never shared.

### 9.6 Child safety

All uploaded media is hash-matched against databases of known child sexual abuse material, and matches are reported as the law requires. Message text is never scanned.

### 9.7 Retention and deletion

- Disappearing messages are deleted on their timer, and their data keys are destroyed.
- When an account is deleted, its key is destroyed immediately and the data is purged within 30 days.
- IP addresses are kept for 30 days at most.
- No third-party analytics, advertising or tracking scripts run on Vow.

---

## 10. Roadmap

| Stage | Outcome |
|---|---|
| **1. Foundations** | Project setup, automated testing and deployment pipeline |
| **2. Accounts and security** | Sign-up, passwords and 2FA, passkeys, sessions, basic bot defenses |
| **3. Profiles, encryption, privacy tiers** | Encrypted profiles and media; Public, Private and Hidden tiers |
| **4. Friends and Audiences** | Friend requests with required Audiences, blind requests, blocking |
| **5. Posts and feed** | The core social loop. **First private demo** |
| **6. Real-time chat** | 1:1 and group chat, disappearing messages, chat lock |
| **7. Humans-only v1** | Risk scoring, enforcement, appeals |
| **8. Trust, safety and legal** | Reporting, moderation, child-safety matching, legal-request process, deletion and export |
| **9. Hardening and performance** | Security review, load testing, optimization |
| **10. Scale-out** | Managed keys, multi-server real-time, background workers, caching |
| **11. Beta launch** | Invite-only beta, policies published, monitoring |
| **Later** | Mobile apps, stories, video, communities, calls |

---

## 11. Business model

| Option | Notes |
|---|---|
| **Freemium subscription** (proposed) | Free core product; paid tier for extra storage, larger groups, custom nicknames and more Audiences. Fits the no-ads, no-data-sale vows |
| Creator subscriptions (later) | Revenue share on paid creator content |

Advertising and data monetization are permanently excluded by the vows.

---

## 12. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Network effects: people go where their friends are | High | Invite-based growth; friend import by invite link; strong first-week experience |
| Bots adapt to defenses | High | Layered defenses, frequent rule updates, coordinated-behavior detection |
| Wrongly restricting real people | High | Human review for suspensions, fast appeals, accessibility safeguards |
| Hidden-tier leaks through side channels | High | Uniform responses, timing equalization, automated leak tests, external review |
| A data breach, since platform keys mean content is decryptable server-side | High | Per-user keys in a key management service, encryption at rest, audited access, two-person key control, regular security review |
| Regulatory change (online safety, child-safety laws) | Medium | Legal review before beta; policies designed for compliance |
| Name conflicts ("Vow" is used by other apps) | Medium | Trademark clearance before public launch; backup name |
| Single-founder capacity | Medium | Staged roadmap; simple-first architecture; automated testing and deployment |

---

## 13. Open questions

| Question | Needed by |
|---|---|
| Minimum age and launch regions | Before beta |
| Notification wording per jurisdiction (US, EU, UK) | Before beta |
| Trademark clearance for "Vow" | Before public use of the name |
| Pricing of the paid tier | Before beta |

---

## 14. Project status and sponsorship

| | |
|---|---|
| Current status | Product requirements, design and delivery plan complete; implementation starting |
| Team | [Founder name]: product, engineering, design |
| Funding needs | [To be completed by founder: e.g. infrastructure, security audit, legal counsel] |
| Next milestone | First private demo (end of Stage 5) |
| Contact | [Email] |

---

## 15. Glossary

| Term | Meaning |
|---|---|
| Audience | A private group of friends that a post can be shared with |
| Privacy tier | Public, Private or Hidden: how findable an account is |
| Blind request | A friend request whose response never reveals whether the account exists |
| Platform-managed keys | Encryption keys created and protected by Vow's key management system, not held by users |
| Crypto-shredding | Destroying an encryption key so the data it protects can never be read again |
| Chat lock | Hiding chosen chats behind re-authentication |
| Transparency report | A public report of legal requests and enforcement actions |

## Sources (market references)

- [VERO on the App Store](https://apps.apple.com/app/id971055041)
- [MeWe on the App Store](https://apps.apple.com/us/app/id918464474)
- [TAPP on the App Store](https://apps.apple.com/us/app/tapp/id1501205634)
- [Favs: Private Social Network](https://apps.apple.com/us/app/-/id6451123823)
- [IronCircles](https://apps.apple.com/us/app/id1634856740?l=en-us)
