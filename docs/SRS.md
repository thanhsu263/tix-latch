# High-Load Event Ticketing System (working title) — Software Requirements Specification

| | |
|---|---|
| Version | 0.1 |
| Status | Draft |
| Authors | Member A, Member B |
| Last updated | 2026-12-02 |
| Repository | [thanhsu263/tix-latch](https://github.com/thanhsu263/tix-latch) (public) |

## Record of Changes

| Date | Version | Author | Change |
|---|---|---|---|
| 2026-12-02 | 0.1 | Member A (AI-assisted) | Recorded the technology stack and public repository decision from [OI-11](https://github.com/thanhsu263/tix-latch/issues/11). |
| 2026-12-02 | 0.1 | Member A (AI-assisted) | Confirmed the use case priorities in [OI-29](https://github.com/thanhsu263/tix-latch/issues/29). Moved UC-17 to Must and UC-14 to Should. Clarified the four-week fallback for UC-05. |
| 2026-12-01 | 0.1 | Member A, Member B (AI-assisted draft) | Initial draft |

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [Functional Requirements](#3-functional-requirements)
4. [Data Requirements](#4-data-requirements)
5. [Consistency and Concurrency Requirements](#5-consistency-and-concurrency-requirements)
6. [External Interface Requirements](#6-external-interface-requirements)
7. [Quality Attributes](#7-quality-attributes)
8. [Business Rules](#8-business-rules)
9. [Messages and Error Codes](#9-messages-and-error-codes)
10. [Traceability Matrix](#10-traceability-matrix)
11. [Open Issues](#11-open-issues)

---

## 1. Introduction

### 1.1 Purpose

This document specifies what the event ticketing system must do and how well it must do it. It covers actors, use cases, system functions, data, state machines, correctness and quality targets, business rules and error codes. The team uses it to build and test the MVP. Reviewers and recruiters use it to see what was required and how each requirement is verified. Design decisions live in `docs/architecture.md` and `docs/adr/`, not here.

### 1.2 Problem Statement

Popular concerts sell out in minutes, and ticket sites in Vietnam have failed under the opening rush. In May 2025 the site selling a concert featuring G-Dragon went down 30 seconds after sales opened, buyers were logged out, and the organizer had to reschedule the sale (see 1.5). Bots and scalpers used the outage to hoard tickets. The system must sell a fixed number of tickets to thousands of simultaneous buyers without overselling, without charging anyone twice, and without letting bots or abandoned holds take tickets from real buyers.

### 1.3 Scope

**In scope:**
- Ticket sales by ticket type (for example VIP and GA), without a seat map.
- A virtual waiting room that admits buyers in batches.
- Time-limited holds with automatic release.
- Sandbox payment with an idempotent payment notification.
- QR tickets delivered by email and shown in the buyer's account.
- A check-in screen for gate staff.
- Organizer pages: create events, publish and pause sales, live sales dashboard, buyer list export, staff assignment.
- A minimal Admin area: approve organizers, lock accounts, view system health.
- Bot protection: rate limits, human verification, per-account ticket limit.
- Concurrency tests and local load tests, with results in `docs/benchmark.md`.

**Out of scope:**
- Real payments — they require a business license.
- Refunds inside the system — Later. An order paid after expiry is marked `NEEDS_REFUND` and the Admin handles it outside the system.
- Seat selection — Later.
- SMS OTP — not needed for the goal, and it costs money.
- Microservices and Kubernetes — one application running as several instances is enough.
- Mobile app — the web frontend covers all actors.
- Load testing the online demo — free tiers are rate-limited and the numbers would be meaningless.

### 1.4 Definitions and Acronyms

| Term | Definition |
|---|---|
| Event | A concert or show with a venue, a start time and a sale window. |
| Ticket type | A class of ticket for one event (for example VIP), with a name, a price and a total quantity. |
| Reserved quantity | For one ticket type, the number of tickets held plus sold. |
| Remaining quantity | Total quantity minus reserved quantity. |
| Order | A Buyer's request for one or more ticket types of one event, with a status from the order state machine (4.2.1). |
| Hold | The reserved quantity of an order in `PENDING_PAYMENT`. A hold ends when the order is paid, cancelled, fails or expires. |
| Hold duration | Time from order creation to `expires_at`. Fixed at 10 minutes (BR-06). |
| Release | Returning a hold's quantity to the remaining quantity and to the Buyer's per-user count. |
| Waiting room | A per-event queue that orders Buyers by join time and admits them in batches. |
| Pass token | A token issued to a Buyer admitted from the waiting room. It is required to place an order (BR-05). |
| Payment notification | A server-to-server message from the Payment Gateway that reports the result of a payment. Also called IPN. |
| Inventory cache | The in-memory copy of remaining quantities and per-user counts that rejects requests before they reach the database. The database stays the source of truth. |
| Ticket code | The random, unique value printed in a ticket's QR code. |
| Check-in | Marking a ticket as used at the gate. |
| Outbox | A table where a message is recorded in the same transaction as the state change that causes it, then relayed to the message broker. |
| Idempotency key | A client-chosen value sent with a request so that retries return the first result instead of repeating the side effect. |
| Guest | A visitor who is not signed in. Guests act as Buyers for UC-01 only. |
| v0, v1, v2 | The three inventory strategies compared in the benchmark (7.1). v0 is deliberately incorrect. |
| API | Application Programming Interface. |
| BR | Business Rule. |
| CI | Continuous Integration. |
| CSV | Comma-Separated Values. |
| DB | Database. |
| HTTP(S) | Hypertext Transfer Protocol (Secure). |
| IPN | Instant Payment Notification, VNPay's name for a payment notification. |
| MC | Misuse Case. |
| MoSCoW | Must, Should, Could, Won't priority scheme. |
| MVP | Minimum Viable Product. |
| NFR | Non-Functional Requirement. |
| OI | Open Issue. |
| p95 | 95th-percentile response time. |
| QR | Quick Response (2D barcode). |
| RFC | Request for Comments (IETF standard). |
| SF | System Function. |
| SMTP | Simple Mail Transfer Protocol. |
| TBD | To Be Decided. Every TBD has an OI. |
| UC | Use Case. |

### 1.5 References

**Internal:**
- `docs/plan/PROJECT_OVERVIEW.md` — context, actors, misuse cases, scope.
- `docs/plan/IMPLEMENTATION_PLAN.md` — data, state machine, purchase flow, API, roadmap, tests.
- `docs/architecture.md` — architecture and purchase flow (planned).
- `docs/adr/` — design decisions (planned).
- `docs/benchmark.md` — load test results (planned).

**Standards and external documents:**
- ISO/IEC/IEEE 29148:2018, Systems and software engineering — Requirements engineering.
- [RFC 9457, Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457).
- [VNPay sandbox API documentation](https://sandbox.vnpayment.vn/apis/).
- [Cloudflare Turnstile documentation](https://developers.cloudflare.com/turnstile/).

**The incident cited in 1.2:**
- [Kenh14: Bán vé sớm mega concert có G-Dragon, website mở 30 giây đã sập](https://kenh14.vn/ban-ve-som-mega-concert-co-g-dragon-website-mo-30-giay-da-sap-phai-to-chuc-2-dem-moi-dap-ung-du-hang-chuc-nghin-nguoi-xep-hang-215250520144918863.chn) (Vietnamese)
- [VTC News: Web bán vé concert có G-Dragon quá tải, tạm dừng để khắc phục](https://vtcnews.vn/web-ban-ve-concert-co-g-dragon-qua-tai-tam-dung-de-khac-phuc-ar944396.html) (Vietnamese)
- [Znews: Cuộc cạnh tranh của các nền tảng bán vé concert ở Việt Nam](https://znews.vn/cuoc-canh-tranh-cua-cac-nen-tang-ban-ve-concert-o-viet-nam-post1695736.html) (Vietnamese)

---

## 2. Overall Description

### 2.1 Product Context

The system is a web application with a backend API and a browser frontend. Buyers, Organizers, Check-in Staff and Admins use it through the browser. It sends payment requests to a Payment Gateway and receives payment notifications back. It sends ticket emails through an Email Service and checks waiting-room joins with a Human Verification Service. A Scheduler inside the system runs time-based functions (3.3).

Figure 1 shows the system and the external parties it exchanges data with.

![Figure 1. Context diagram](img/context.svg)

*Figure 1. Context diagram*

| External party | Data in | Data out |
|---|---|---|
| Buyer | Registration, sign-in, waiting-room joins, orders, payment start, cancellations | Event list and detail, queue position, pass token, order status, tickets with QR codes |
| Organizer | Organizer application, events, ticket types, publish/pause/resume, staff assignments | Live sales figures, buyer list (CSV) |
| Check-in Staff | Ticket codes | Check-in result |
| Admin | Organizer approvals, account locks | Pending organizer applications, system health |
| Payment Gateway | Payment notifications, Buyer return redirect | Payment request (redirect URL with signed parameters) |
| Email Service | — | Ticket emails with QR codes |
| Human Verification Service | Verification result | Verification token to check |

### 2.2 Actors

| Actor | Type | Description | Main goals |
|---|---|---|---|
| Buyer | Human | A person with a `BUYER` account. Guests act as Buyers for browsing only. | Get tickets for an event fairly, pay once, receive QR tickets. |
| Organizer | Human | A person with an `ORGANIZER` account who runs events. Must be approved by an Admin (BR-02). | Set up events, control sales, see results, export buyers, staff the gate. |
| Check-in Staff | Human | A person with a `STAFF` account, assigned to events by an Organizer. | Admit valid ticket holders, reject used or invalid tickets. |
| Admin | Human | A person with an `ADMIN` account who operates the platform. | Approve organizers, lock abusive accounts, watch system health, handle `NEEDS_REFUND` orders outside the system. |
| Payment Gateway | External system | VNPay sandbox or the mock gateway (OI-09). | Collect payment and report the result. |
| Email Service | External system | SMTP server. Mailpit when running locally; demo provider in OI-31. | Deliver ticket emails. |
| Human Verification Service | External system | Cloudflare Turnstile. | Tell humans from bots when a Buyer joins the waiting room. |
| Scheduler | Time | Runs the system functions in 3.3 on a timer, on startup or on a message. | Open sales, admit batches, expire holds, relay messages, reconcile inventory. |

### 2.3 Misuse Cases

MC-01 to MC-03 come from the project overview. MC-04 to MC-06 follow from requirements in the implementation plan.

| ID | Misuser | Threat | Required countermeasure | Related |
|---|---|---|---|---|
| MC-01 | Bot | Floods the system with requests when sales open, slowing or blocking real Buyers. | The system must reject requests above a per-IP and per-account rate limit with `RATE_LIMIT_EXCEEDED`. A waiting-room join must pass human verification. | NFR-SEC-01, NFR-SEC-02, UC-04 |
| MC-02 | Scalper | Uses several accounts to buy more than the per-user limit. | The system must enforce `max_per_user` per account, rate-limit per IP, and let the Admin lock suspicious accounts. This cannot be fully prevented; the README must state the limitation. A per-device or per-IP ticket limit is open (OI-25). | BR-04, BR-01, NFR-SEC-01, UC-18 |
| MC-03 | Scalper | Holds tickets without paying so others cannot buy them. | Holds must expire after the hold duration and be released automatically. A cap on holds is open (OI-04). | BR-06, BR-09, SF-03, NFR-CAP-01 |
| MC-04 | Attacker | Sends a forged or replayed payment notification to mark an order `PAID`. | The system must reject notifications with an invalid signature and must record each gateway transaction ID once. | BR-10, BR-11, NFR-SEC-03, UC-09 |
| MC-05 | Attacker | Guesses or copies a ticket code to enter the venue. | Ticket codes must be random and unique; a ticket can be checked in once only. | BR-13, BR-14, NFR-COR-08, UC-16 |
| MC-06 | Bot | Calls the order API directly to skip the waiting room. | An order request without a valid pass token must be rejected with `WAITING_ROOM_PASS_INVALID`. | BR-05, UC-05 |

### 2.4 Constraints

- **Budget:** zero. Only free tools and services.
- **Team and time:** 2 people, 8 weeks.
- **Backend stack** uses Java 26 and Spring Boot 4.2.0. Use the Maven Wrapper to run the Maven build.
- **Frontend stack** uses React and TypeScript (`.tsx` components) with Vite, TanStack Router, TanStack Query and Tailwind CSS.
- **Message broker** is RabbitMQ.
- **Data stores:** PostgreSQL is the source of truth. Redis is the inventory cache and waiting-room store.
- **Deployment shape:** one application that runs as several identical instances. No microservices, no Kubernetes. Any instance must be able to serve any request; no instance keeps request state in its own memory.
- **Payments:** sandbox and mock only. No real money moves.
- **Environments:** local run with Docker Compose. The online demo runs on free tiers (Render, Neon, Upstash, CloudAMQP, Vercel). Load tests run only locally (7.1).
- **Language:** all code and documents in English.

### 2.5 Assumptions and Dependencies

**Assumptions:**
- The Payment Gateway can deliver the same payment notification more than once, late, or out of order.
- The message broker delivers each message at least once; a consumer can receive a message twice.
- Server time is the only clock used for holds, sale windows and pass tokens. Client clocks are not trusted.
- Buyers use a desktop or mobile browser with JavaScript enabled.

**Dependencies:**
- VNPay sandbox registration can take several days. The mock gateway removes this dependency (OI-09).
- VNPay sends payment notifications to a public URL, so local runs use the mock gateway.
- Cloudflare Turnstile free tier.
- An SMTP service: Mailpit locally; the demo provider is open (OI-31).
- Free-tier quotas (Upstash, CloudAMQP) limit the demo. The demo can use a slower waiting-room refresh than NFR-USE-01, which applies to local runs.

---

## 3. Functional Requirements

### 3.1 Use Case Overview

Figure 2 shows the use cases grouped by actor. The Scheduler does not appear; its functions are in 3.3.

![Figure 2. Use case diagram](img/use-cases.svg)

*Figure 2. Use case diagram*

The eight-week MVP includes all use cases in the table. The four-week fallback keeps Must use cases and can defer Should use cases. Organizer approval (UC-17) stays in the fallback because BR-02 requires it before publishing.

The detailed use cases describe the eight-week MVP. In the four-week fallback, Buyers can reserve tickets directly (UC-05), subject to rate limits, while the waiting room (UC-04) is deferred. The full MVP requires a waiting-room pass under BR-05.

| ID | Use Case | Primary Actor | Priority | Release |
|---|---|---|---|---|
| UC-01 | Browse events | Buyer | Must | MVP |
| UC-02 | Register an account | Buyer | Must | MVP |
| UC-03 | Sign in and sign out | Buyer, Organizer, Check-in Staff, Admin | Must | MVP |
| UC-04 | Join the waiting room | Buyer | Should | MVP |
| UC-05 | Reserve tickets | Buyer | Must | MVP |
| UC-06 | Pay for an order | Buyer | Must | MVP |
| UC-07 | Cancel an unpaid order | Buyer | Must | MVP |
| UC-08 | View my tickets | Buyer | Must | MVP |
| UC-09 | Receive a payment notification | Payment Gateway | Must | MVP |
| UC-10 | Apply for an organizer account | Organizer | Must | MVP |
| UC-11 | Create and edit an event | Organizer | Must | MVP |
| UC-12 | Publish, pause and resume ticket sales | Organizer | Must | MVP |
| UC-13 | Monitor sales in real time | Organizer | Should | MVP |
| UC-14 | Export the buyer list | Organizer | Should | MVP |
| UC-15 | Assign check-in staff | Organizer | Must | MVP |
| UC-16 | Check in a ticket | Check-in Staff | Must | MVP |
| UC-17 | Approve an organizer | Admin | Must | MVP |
| UC-18 | Lock a user account | Admin | Should | MVP |
| UC-19 | View system health | Admin | Should | MVP |

### 3.2 Use Case Specifications

**Common exceptions.** These apply to every use case whose Exceptions list names them:
- **CE1 — Not signed in:** the request has no valid access token. The system returns `AUTH_UNAUTHENTICATED` and changes nothing.
- **CE2 — Not allowed:** the actor's role is not allowed by the authorization matrix (3.4), or the resource belongs to another Organizer. The system returns `AUTH_FORBIDDEN` and changes nothing.
- **CE3 — Rate limit:** the caller exceeds a rate limit (NFR-SEC-01). The system returns `RATE_LIMIT_EXCEEDED` and changes nothing.
- **CE4 — Unexpected failure:** an internal error occurs. The system returns `INTERNAL_ERROR` and leaves no partial change.

#### 3.2.1 UC-01 Browse events

| Field | Detail |
|---|---|
| Primary Actor | Buyer (including Guests) |
| Secondary Actors | None |
| Trigger | The Buyer opens the event list or an event detail page. |
| Preconditions | PRE-1 None. Sign-in is not required. |
| Postconditions | POST-1 (success) The Buyer sees events that are not in `DRAFT`.<br>POST-2 (failure) No data changes. |
| Business Rules | None |
| Related NFRs | NFR-PERF-01 |
| Interface | `GET /api/events`, `GET /api/events/{id}` ; Event list, Event detail |

**Normal Flow**
1. The Buyer opens the event list.
2. The system returns every event whose status is not `DRAFT`, with name, venue, start time, sale start and end times, and status.
3. The Buyer selects an event.
4. The system returns the event detail: the fields in step 2, `max_per_user`, and each ticket type with name and price. (see E1)

**Exceptions**
- **E1 — Event not found:** the event does not exist or is in `DRAFT`. The system returns `EVENT_NOT_FOUND`.

**Acceptance Criteria**
- AC-1: Given a `DRAFT` event, when a Guest opens the event list, then the event is not listed.
- AC-2: Given a `DRAFT` event, when a Guest requests its detail, then the system returns `EVENT_NOT_FOUND`.
- AC-3: Given a `PUBLISHED` event with two ticket types, when a Guest opens its detail, then both ticket types and their prices are shown without sign-in.

#### 3.2.2 UC-02 Register an account

| Field | Detail |
|---|---|
| Primary Actor | Buyer |
| Secondary Actors | None |
| Trigger | A Guest submits the registration form. |
| Preconditions | PRE-1 The Guest is not signed in. |
| Postconditions | POST-1 (success) A new account exists with role `BUYER` and status `ACTIVE`.<br>POST-2 (failure) No account is created. |
| Business Rules | None |
| Related NFRs | NFR-SEC-05 |
| Interface | `POST /api/auth/register` ; Register |

**Normal Flow**
1. The Guest enters an email address and a password and submits.
2. The system validates the input. (see E1)
3. The system checks that no account uses this email. (see E2)
4. The system stores the account with role `BUYER`, status `ACTIVE`, and a one-way hash of the password.
5. The system confirms the registration. The Buyer can now sign in (UC-03).

Email verification is open (OI-06). The password policy is open (OI-26).

**Exceptions**
- CE3 applies.
- **E1 — Invalid input:** the email is malformed or the password does not meet the policy. The system returns `VALIDATION_FAILED`.
- **E2 — Email taken:** an account with this email exists. The system returns `AUTH_EMAIL_TAKEN`.

**Acceptance Criteria**
- AC-1: Given no account for `a@example.com`, when a Guest registers with it, then an `ACTIVE` `BUYER` account exists and the stored password differs from the submitted one.
- AC-2: Given an account for `a@example.com`, when a Guest registers with it again, then the system returns `AUTH_EMAIL_TAKEN` and the account count is unchanged.
- AC-3: Given the email `not-an-email`, when a Guest registers, then the system returns `VALIDATION_FAILED`.

#### 3.2.3 UC-03 Sign in and sign out

| Field | Detail |
|---|---|
| Primary Actor | Buyer, Organizer, Check-in Staff, Admin |
| Secondary Actors | None |
| Trigger | The actor submits the sign-in form, the client renews the session, or the actor signs out. |
| Preconditions | PRE-1 The account exists. |
| Postconditions | POST-1 (success) The actor holds a session that grants the account's role; or, after sign-out, the session can no longer be renewed.<br>POST-2 (failure) No session is issued. |
| Business Rules | BR-01 |
| Related NFRs | NFR-SEC-04, NFR-SEC-05 |
| Interface | `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout` ; Sign in |

**Normal Flow**
1. The actor enters email and password and submits.
2. The system checks the credentials. (see E1)
3. The system checks that the account is `ACTIVE`. (see E2)
4. The system issues an access token and a renewal (refresh) token. Token lifetimes are open (OI-26).
5. The client uses the access token on later requests.

**Alternative Flows**
- **A1 — Renew session:** when the access token expires, the client sends the refresh token. The system checks it (see E3) and that the account is `ACTIVE` (see E2), then issues a new access token.
- **A2 — Sign out:** the actor signs out. The system invalidates the refresh token. A later renewal with it fails with E3.

**Exceptions**
- CE3 applies.
- **E1 — Wrong credentials:** the email is unknown or the password is wrong. The system returns `AUTH_INVALID_CREDENTIALS` and does not say which one was wrong.
- **E2 — Account locked:** the account is `LOCKED` (BR-01). The system returns `AUTH_ACCOUNT_LOCKED` and issues no token.
- **E3 — Invalid refresh token:** the refresh token is missing, expired or invalidated. The system returns `AUTH_UNAUTHENTICATED`.

**Acceptance Criteria**
- AC-1: Given an `ACTIVE` account, when the actor signs in with the right password, then the system issues an access token and a refresh token.
- AC-2: Given a `LOCKED` account, when the actor signs in with the right password, then the system returns `AUTH_ACCOUNT_LOCKED`.
- AC-3: Given an actor who signed out, when the client renews with the old refresh token, then the system returns `AUTH_UNAUTHENTICATED`.

#### 3.2.4 UC-04 Join the waiting room

| Field | Detail |
|---|---|
| Primary Actor | Buyer |
| Secondary Actors | Human Verification Service |
| Trigger | The Buyer chooses to join the waiting room on an event detail page. |
| Preconditions | PRE-1 The Buyer is signed in and `ACTIVE`.<br>PRE-2 The event accepts waiting-room joins. Joins are accepted while the event is `ON_SALE`; whether a `PUBLISHED` event accepts joins before sales open is open (OI-12). |
| Postconditions | POST-1 (success) The Buyer is in the event's queue and knows the queue position; after admission (SF-02) the Buyer holds a pass token.<br>POST-2 (failure) The Buyer is not added to the queue. |
| Business Rules | BR-05 |
| Related NFRs | NFR-SEC-01, NFR-SEC-02, NFR-USE-01, NFR-COR-02, NFR-AVL-04 |
| Interface | `POST /api/events/{id}/waiting-room`, `GET /api/events/{id}/waiting-room/me` ; Waiting room |

**Normal Flow**
1. The Buyer chooses to join. The client completes human verification and sends the verification token.
2. The system applies rate limits. (see CE3)
3. The system checks the verification token with the Human Verification Service. (see E1)
4. The system checks that the event exists and accepts joins. (see E2, E3)
5. The system adds the Buyer to the event's queue, ordered by join time. (see A1, E5)
6. The system returns the Buyer's queue position.
7. The client requests the Buyer's status at the interval in NFR-USE-01. The system returns the current position. (see E4)
8. After SF-02 admits the Buyer, the status response contains the pass token and its expiry time (BR-05).
9. The Buyer continues with UC-05.

**Alternative Flows**
- **A1 — Already in the queue:** at step 5, the Buyer is already in this event's queue. Whether the Buyer keeps the original position or moves to the end is open (OI-12). Return to step 6.

**Exceptions**
- CE1, CE3 apply.
- **E1 — Verification failed:** the Human Verification Service rejects the token, or the token is missing. The system returns `WAITING_ROOM_HUMAN_CHECK_FAILED`.
- **E2 — Event not found:** the event does not exist or is in `DRAFT`. The system returns `EVENT_NOT_FOUND`.
- **E3 — Event not accepting joins:** the event does not accept joins (PRE-2). The system returns `EVENT_NOT_ON_SALE`.
- **E4 — Not in queue:** the Buyer requests a status without having joined, or after the pass token expired. The system returns `WAITING_ROOM_NOT_IN_QUEUE`.
- **E5 — Queue store unavailable:** the inventory cache that holds the queue is unavailable. The system returns `SERVICE_UNAVAILABLE`. The final behavior depends on OI-02.

**Acceptance Criteria**
- AC-1: Given the Human Verification Service rejects the token, when the Buyer joins, then the system returns `WAITING_ROOM_HUMAN_CHECK_FAILED` and the Buyer is not in the queue.
- AC-2: Given Buyer X joined before Buyer Y, when SF-02 admits one Buyer, then X receives a pass token and Y does not.
- AC-3: Given a Buyer who never joined, when the Buyer requests a status, then the system returns `WAITING_ROOM_NOT_IN_QUEUE`.

#### 3.2.5 UC-05 Reserve tickets

| Field | Detail |
|---|---|
| Primary Actor | Buyer |
| Secondary Actors | None |
| Trigger | The Buyer submits a ticket selection. |
| Preconditions | PRE-1 The Buyer is signed in.<br>PRE-2 The Buyer holds a pass token for the event (UC-04). |
| Postconditions | POST-1 (success) An order exists in `PENDING_PAYMENT` with its items, unit prices, total and `expires_at`. The remaining quantity and the Buyer's per-user count reflect the hold.<br>POST-2 (failure) No order is created. Remaining quantities and the Buyer's per-user count are unchanged. |
| Business Rules | BR-01, BR-03, BR-04, BR-05, BR-06, BR-07, BR-08 |
| Related NFRs | NFR-COR-01, NFR-COR-02, NFR-COR-03, NFR-COR-06, NFR-AVL-04, NFR-SEC-01 |
| Interface | `POST /api/orders` (headers: idempotency key, pass token), `GET /api/orders/{id}` ; Checkout |

**Normal Flow**
1. The Buyer selects one or more ticket types of one event and a quantity for each, then submits.
2. The system checks that the account is `ACTIVE` (BR-01) and applies rate limits. (see E1, CE3)
3. The system checks that the request carries an idempotency key. (see E2, A1)
4. The system checks that the pass token is valid for this event (BR-05). (see E3)
5. The system checks that the event is `ON_SALE` (BR-03). (see E4)
6. The system validates the selection: every ticket type belongs to the event and every quantity is a positive integer. (see E5)
7. In one atomic step, the system checks that the requested quantity plus the Buyer's held and bought quantity for this event does not exceed `max_per_user` (BR-04), checks that each ticket type has enough remaining quantity, and reserves the quantity. No other order can interleave with this step. (see E6, E7, E8)
8. The system stores the order in `PENDING_PAYMENT` with the current unit price of each item (BR-07), the total, and `expires_at` = now + hold duration (BR-06). (see E9)
9. The system returns the order ID, items, total and `expires_at`.

**Alternative Flows**
- **A1 — Repeated idempotency key:** at step 3, the Buyer already has an order with this idempotency key. The system returns that order unchanged and reserves nothing. The use case ends. Handling of the same key with a different selection is open (OI-28).

**Exceptions**
- CE1, CE3, CE4 apply.
- **E1 — Account locked:** the account is `LOCKED`. The system returns `AUTH_ACCOUNT_LOCKED`.
- **E2 — Missing idempotency key:** the system returns `ORDER_IDEMPOTENCY_KEY_MISSING`.
- **E3 — Invalid pass token:** the pass token is missing, expired, or issued for another event. The system returns `WAITING_ROOM_PASS_INVALID`. Single-use rules and binding to the Buyer are open (OI-03, OI-12).
- **E4 — Event not on sale:** the event is not `ON_SALE`. The system returns `EVENT_NOT_ON_SALE`.
- **E5 — Invalid selection:** the system returns `VALIDATION_FAILED`.
- **E6 — Per-user limit:** the request would exceed `max_per_user`. The system returns `ORDER_LIMIT_EXCEEDED` and reserves nothing.
- **E7 — Sold out:** a requested ticket type lacks remaining quantity. The system returns `ORDER_SOLD_OUT` and reserves nothing.
- **E8 — Inventory cache unavailable:** the system returns `SERVICE_UNAVAILABLE` or uses a slower database path, depending on OI-02.
- **E9 — Storing fails:** the order cannot be stored. The system releases the quantity reserved in step 7 and returns `INTERNAL_ERROR`.

**Acceptance Criteria**
- AC-1: Given one remaining VIP ticket, when two Buyers request it at the same moment, then one receives an order and the other receives `ORDER_SOLD_OUT`.
- AC-2: Given `max_per_user` = 4 and a Buyer holding 3 tickets for the event, when the Buyer requests 2 more, then the system returns `ORDER_LIMIT_EXCEEDED` and remaining quantities are unchanged.
- AC-3: Given a successful order, when the Buyer resends the same request with the same idempotency key, then the system returns the same order ID and the remaining quantity drops only once.
- AC-4: Given an event in `PAUSED`, when a Buyer with a valid pass token submits, then the system returns `EVENT_NOT_ON_SALE`.
- AC-5: Given a pass token issued more than 10 minutes ago, when the Buyer submits, then the system returns `WAITING_ROOM_PASS_INVALID`.

#### 3.2.6 UC-06 Pay for an order

| Field | Detail |
|---|---|
| Primary Actor | Buyer |
| Secondary Actors | Payment Gateway |
| Trigger | The Buyer chooses to pay for an order. |
| Preconditions | PRE-1 The Buyer is signed in.<br>PRE-2 The Buyer owns an order in `PENDING_PAYMENT`. |
| Postconditions | POST-1 (success) The Buyer is redirected to the Payment Gateway with a payment request for the order total. The order status does not change in this use case.<br>POST-2 (failure) No payment request is created; the order is unchanged. |
| Business Rules | BR-08, BR-10 |
| Related NFRs | NFR-COR-05, NFR-SEC-03 |
| Interface | `POST /api/orders/{id}/payment`, `GET /api/mock-gateway/{orderId}` ; Checkout, Mock gateway, Payment result |

**Normal Flow**
1. The Buyer chooses to pay for an order.
2. The system checks that the order exists and belongs to the Buyer. (see E1)
3. The system checks that the order is `PENDING_PAYMENT` and that now is before `expires_at`. (see E2, E3)
4. The system builds a payment request for the order total and returns the Payment Gateway URL.
5. The Buyer completes payment on the gateway page. On the mock gateway the Buyer chooses "Success" or "Fail". (see A1)
6. The Payment Gateway redirects the Buyer to the payment result page and sends a payment notification (UC-09).
7. The payment result page shows the order status held by the system. It never changes the status (BR-10).

**Alternative Flows**
- **A1 — Buyer abandons payment:** at step 5, the Buyer leaves the gateway page. The order stays `PENDING_PAYMENT` until it is paid, cancelled (UC-07) or expired (SF-03).

**Exceptions**
- CE1 applies.
- **E1 — Order not found:** the order does not exist or belongs to another Buyer. The system returns `ORDER_NOT_FOUND`.
- **E2 — Order expired:** the order is `EXPIRED`, or now is at or after `expires_at`. The system returns `ORDER_EXPIRED`.
- **E3 — Wrong order status:** the order is `PAID`, `CANCELLED`, `FAILED` or `NEEDS_REFUND`. The system returns `ORDER_INVALID_STATE`.

**Acceptance Criteria**
- AC-1: Given the Buyer returns to the result page with success parameters and no payment notification has arrived, when the page loads, then the order status is still `PENDING_PAYMENT`.
- AC-2: Given an order past `expires_at`, when the Buyer chooses to pay, then the system returns `ORDER_EXPIRED` and no gateway URL.
- AC-3: Given an order owned by another Buyer, when the Buyer chooses to pay for it, then the system returns `ORDER_NOT_FOUND`.

#### 3.2.7 UC-07 Cancel an unpaid order

| Field | Detail |
|---|---|
| Primary Actor | Buyer |
| Secondary Actors | None |
| Trigger | The Buyer chooses to cancel an order. |
| Preconditions | PRE-1 The Buyer is signed in.<br>PRE-2 The Buyer owns the order. |
| Postconditions | POST-1 (success) The order is `CANCELLED` and its hold is released.<br>POST-2 (failure) The order and remaining quantities are unchanged. |
| Business Rules | BR-08, BR-09 |
| Related NFRs | NFR-SEC-04 |
| Interface | `POST /api/orders/{id}/cancel` ; Checkout, Order detail |

**Normal Flow**
1. The Buyer chooses to cancel an order.
2. The system checks that the order exists and belongs to the Buyer. (see E1)
3. The system changes the order from `PENDING_PAYMENT` to `CANCELLED`, only if it is still `PENDING_PAYMENT` (BR-08). (see E2)
4. The system releases the hold (BR-09).
5. The system returns the cancelled order.

**Exceptions**
- CE1 applies.
- **E1 — Order not found:** the order does not exist or belongs to another Buyer. The system returns `ORDER_NOT_FOUND`.
- **E2 — Wrong order status:** the order is not `PENDING_PAYMENT`, including when another flow changed it first. The system returns `ORDER_INVALID_STATE`.

**Acceptance Criteria**
- AC-1: Given a `PENDING_PAYMENT` order for 2 tickets, when the Buyer cancels it, then the order is `CANCELLED`, the remaining quantity rises by 2 and the Buyer's per-user count falls by 2.
- AC-2: Given a `PAID` order, when the Buyer cancels it, then the system returns `ORDER_INVALID_STATE` and the order stays `PAID`.
- AC-3: Given a cancel request and a success payment notification for the same order at the same moment, then exactly one of them changes the order status.

#### 3.2.8 UC-08 View my tickets

| Field | Detail |
|---|---|
| Primary Actor | Buyer |
| Secondary Actors | None |
| Trigger | The Buyer opens "My tickets". |
| Preconditions | PRE-1 The Buyer is signed in. |
| Postconditions | POST-1 (success) The Buyer sees their own tickets.<br>POST-2 (failure) Nothing is shown. |
| Business Rules | BR-13 |
| Related NFRs | NFR-SEC-04 |
| Interface | `GET /api/me/tickets` ; My tickets |

**Normal Flow**
1. The Buyer opens "My tickets".
2. The system returns every ticket of the Buyer's orders, with event name, ticket type, ticket code, QR code and status.
3. The Buyer opens a ticket and shows its QR code at the gate.

**Exceptions**
- **E1 — Not signed in:** CE1. The system returns `AUTH_UNAUTHENTICATED`.

**Acceptance Criteria**
- AC-1: Given Buyers X and Y each with tickets, when X opens "My tickets", then only X's tickets are listed.
- AC-2: Given a ticket that was checked in, when the Buyer opens "My tickets", then the ticket shows status `USED`.

#### 3.2.9 UC-09 Receive a payment notification

| Field | Detail |
|---|---|
| Primary Actor | Payment Gateway |
| Secondary Actors | None |
| Trigger | The Payment Gateway sends a payment notification. |
| Preconditions | PRE-1 None. The system accepts notifications at any time. |
| Postconditions | POST-1 (success) The gateway transaction ID has exactly one payment record. The order status follows the state machine (4.2.1). If the order became `PAID`, an `OrderPaid` message is recorded.<br>POST-2 (failure) No data changes. |
| Business Rules | BR-08, BR-09, BR-10, BR-11, BR-12 |
| Related NFRs | NFR-COR-04, NFR-COR-05, NFR-SEC-03 |
| Interface | `POST /api/payments/vnpay/ipn`, `POST /api/payments/mock/ipn` |

**Normal Flow**
1. The Payment Gateway sends a notification with transaction ID, order reference, amount, result and signature.
2. The system verifies the signature. (see E1)
3. The system finds the order. (see E2)
4. The system checks whether a payment record with this transaction ID exists. (see A1)
5. The system records the payment.
6. The result is success and the order is `PENDING_PAYMENT`: the system changes the order to `PAID` only if it is still `PENDING_PAYMENT`, and records an `OrderPaid` message (BR-08, BR-10). (see A2, A3, A4)
7. Steps 5 and 6 succeed or fail together.
8. The system acknowledges the notification in the format the gateway expects (6.3).

Handling of an amount that differs from the order total is open (OI-16).

**Alternative Flows**
- **A1 — Duplicate notification:** at step 4, a payment record with this transaction ID exists (BR-11). The system acknowledges success and changes nothing. The use case ends.
- **A2 — Payment failed:** at step 6, the result is failure and the order is `PENDING_PAYMENT`. The system changes the order to `FAILED` and releases the hold (BR-09). Whether the Buyer can retry instead is open (OI-15). Go to step 7.
- **A3 — Late payment:** at step 6, the result is success and the order is `EXPIRED`. The system changes the order to `NEEDS_REFUND` and issues no tickets (BR-12). Go to step 7.
- **A4 — Other order status:** at step 6, the order is `PAID`, `CANCELLED`, `FAILED` or `NEEDS_REFUND` and the transaction ID is new. Handling is open (OI-15).

**Exceptions**
- **E1 — Invalid signature:** the signature is missing or wrong. The system records nothing and returns `PAYMENT_SIGNATURE_INVALID`.
- **E2 — Unknown order:** no order matches the reference. The system records nothing and returns `PAYMENT_UNKNOWN_ORDER`.

**Acceptance Criteria**
- AC-1: Given a `PENDING_PAYMENT` order, when 5 identical success notifications arrive in parallel, then there is 1 payment record, the order is `PAID`, and 1 `OrderPaid` message is recorded.
- AC-2: Given a notification with a wrong signature, when it arrives, then no payment is recorded and the order status is unchanged.
- AC-3: Given an `EXPIRED` order, when a success notification arrives, then the order becomes `NEEDS_REFUND` and no tickets are issued.
- AC-4: Given a success notification and SF-03 processing the same order at the same moment, then the order ends in exactly one of: `PAID` with tickets, or `EXPIRED` (then `NEEDS_REFUND`) without tickets.

#### 3.2.10 UC-10 Apply for an organizer account

| Field | Detail |
|---|---|
| Primary Actor | Organizer |
| Secondary Actors | None |
| Trigger | The Organizer submits an organizer application. |
| Preconditions | PRE-1 The Organizer is signed in. Which account type applies, and how it gets the `ORGANIZER` role, is open (OI-17). |
| Postconditions | POST-1 (success) A pending application with the organization name exists.<br>POST-2 (failure) No application is stored. |
| Business Rules | BR-02 |
| Related NFRs | NFR-SEC-04 |
| Interface | Endpoint not defined in the plan (OI-17) ; Organizer application |

**Normal Flow**
1. The Organizer enters the organization name and submits.
2. The system validates the input. (see E1)
3. The system checks that the account has no application yet. (see E2)
4. The system stores the application as pending.
5. The system shows the pending status. The Organizer cannot publish events until an Admin approves the application (UC-17, BR-02).

**Exceptions**
- CE1 applies.
- **E1 — Invalid input:** the organization name is missing. The system returns `VALIDATION_FAILED`.
- **E2 — Application exists:** the account already has a pending or approved application. The system returns `ORGANIZER_APPLICATION_EXISTS`.

**Acceptance Criteria**
- AC-1: Given an Organizer without an application, when the Organizer applies, then the application appears in the Admin's pending list (UC-17).
- AC-2: Given a pending application, when the Organizer applies again, then the system returns `ORGANIZER_APPLICATION_EXISTS`.
- AC-3: Given a pending application, when the Organizer publishes an event, then the system returns `ORGANIZER_NOT_APPROVED`.

#### 3.2.11 UC-11 Create and edit an event

| Field | Detail |
|---|---|
| Primary Actor | Organizer |
| Secondary Actors | None |
| Trigger | The Organizer saves the event form or a ticket type form. |
| Preconditions | PRE-1 The Organizer is signed in with role `ORGANIZER`. |
| Postconditions | POST-1 (success) The event and its ticket types are stored. A new event is in `DRAFT`.<br>POST-2 (failure) Nothing changes. |
| Business Rules | BR-04, BR-07 |
| Related NFRs | NFR-SEC-04 |
| Interface | `POST /api/organizer/events`, `PUT /api/organizer/events/{id}`, `POST /api/organizer/events/{id}/ticket-types` ; Event editor |

**Normal Flow**
1. The Organizer enters name, venue, start time, sale start time, sale end time and `max_per_user`, then saves.
2. The system validates the input and stores the event in `DRAFT`. (see E1)
3. The Organizer adds a ticket type with name, price and total quantity.
4. The system validates the input and stores the ticket type. (see E1)
5. The Organizer repeats steps 3–4 for each ticket type, and edits the event while it is in `DRAFT`. (see A1, E2)

**Alternative Flows**
- **A1 — Edit after publish:** at step 5, the event is no longer `DRAFT`. Which fields can change is open (OI-05 for quantities, OI-14 for the rest). A price change never alters existing orders (BR-07).

**Exceptions**
- CE1, CE2 apply. CE2 covers an event owned by another Organizer.
- **E1 — Invalid input:** a required field is missing, a price or quantity is negative, or `max_per_user` is not a positive integer. The system returns `VALIDATION_FAILED`. Cross-field date rules are open (OI-14).
- **E2 — Event not found:** the event ID does not exist. The system returns `EVENT_NOT_FOUND`.

**Acceptance Criteria**
- AC-1: Given an Organizer, when the Organizer creates an event, then it is in `DRAFT` and absent from the public event list (UC-01).
- AC-2: Given an event owned by Organizer X, when Organizer Y edits it, then the system returns `AUTH_FORBIDDEN` and the event is unchanged.
- AC-3: Given a ticket type form with total quantity -5, when the Organizer saves, then the system returns `VALIDATION_FAILED`.

#### 3.2.12 UC-12 Publish, pause and resume ticket sales

| Field | Detail |
|---|---|
| Primary Actor | Organizer |
| Secondary Actors | None |
| Trigger | The Organizer chooses publish, pause or resume on an event. |
| Preconditions | PRE-1 The Organizer is signed in and owns the event. |
| Postconditions | POST-1 (success) The event status changes as in 4.2.2.<br>POST-2 (failure) The event status is unchanged. |
| Business Rules | BR-02, BR-03 |
| Related NFRs | NFR-SEC-04 |
| Interface | `POST /api/organizer/events/{id}/publish`, `.../pause`, `.../resume` ; Event editor, Sales dashboard |

**Normal Flow**
1. The Organizer chooses to publish a `DRAFT` event.
2. The system checks that the Organizer is approved (BR-02). (see E1)
3. The system checks that the event is `DRAFT`. (see E2) Other publish checks are open (OI-14).
4. The system changes the event to `PUBLISHED`. The event appears in the public list (UC-01).
5. At the sale start time, SF-01 changes the event to `ON_SALE`.

**Alternative Flows**
- **A1 — Pause:** the Organizer chooses to pause an `ON_SALE` event. The system changes it to `PAUSED` (see E2). New orders are rejected (BR-03). Whether existing holds can still be paid is open (OI-01).
- **A2 — Resume:** the Organizer chooses to resume a `PAUSED` event. The system changes it to `ON_SALE` (see E2). Resuming after the sale end time is open (OI-13).

**Exceptions**
- CE1, CE2 apply.
- **E1 — Organizer not approved:** the system returns `ORGANIZER_NOT_APPROVED`. This rule awaits confirmation (OI-08).
- **E2 — Wrong event status:** the requested change is not allowed from the current status (4.2.2). The system returns `EVENT_INVALID_STATE`.
- **E3 — Event not found:** the system returns `EVENT_NOT_FOUND`.

**Acceptance Criteria**
- AC-1: Given an Organizer whose application is pending, when the Organizer publishes an event, then the system returns `ORGANIZER_NOT_APPROVED` and the event stays `DRAFT`.
- AC-2: Given an `ON_SALE` event, when the Organizer pauses it and a Buyer then submits an order, then the order request returns `EVENT_NOT_ON_SALE`.
- AC-3: Given a `DRAFT` event, when the Organizer pauses it, then the system returns `EVENT_INVALID_STATE`.
- AC-4: Given a `PAUSED` event, when the Organizer resumes it, then new orders are accepted again.

#### 3.2.13 UC-13 Monitor sales in real time

| Field | Detail |
|---|---|
| Primary Actor | Organizer |
| Secondary Actors | None |
| Trigger | The Organizer opens the sales dashboard of an event. |
| Preconditions | PRE-1 The Organizer is signed in and owns the event. |
| Postconditions | POST-1 (success) The dashboard shows current sales figures and updates without a page reload.<br>POST-2 (failure) No figures are shown. |
| Business Rules | None |
| Related NFRs | NFR-USE-02 |
| Interface | `GET /api/organizer/events/{id}/stats` (live updates) ; Sales dashboard |

**Normal Flow**
1. The Organizer opens the sales dashboard of an event.
2. The system returns, per ticket type and in total, the number of tickets sold and the revenue. The exact figures and the revenue definition are open (OI-23).
3. While the dashboard is open, the system pushes updated figures without a page reload (NFR-USE-02).

**Exceptions**
- CE1, CE2 apply.
- **E1 — Event not found:** the system returns `EVENT_NOT_FOUND`.

**Acceptance Criteria**
- AC-1: Given an open dashboard, when an order for the event becomes `PAID`, then the sold count updates within the NFR-USE-02 target without a reload.
- AC-2: Given an event owned by Organizer X, when Organizer Y opens its dashboard, then the system returns `AUTH_FORBIDDEN`.

#### 3.2.14 UC-14 Export the buyer list

| Field | Detail |
|---|---|
| Primary Actor | Organizer |
| Secondary Actors | None |
| Trigger | The Organizer chooses to export the buyer list of an event. |
| Preconditions | PRE-1 The Organizer is signed in and owns the event. |
| Postconditions | POST-1 (success) The Organizer receives a CSV file of the event's buyers.<br>POST-2 (failure) No file is produced. |
| Business Rules | None |
| Related NFRs | NFR-SEC-04 |
| Interface | `GET /api/organizer/events/{id}/buyers.csv` ; Sales dashboard |

**Normal Flow**
1. The Organizer chooses to export the buyer list.
2. The system builds a CSV file with one row per buyer of a `PAID` order for this event. The columns are open (OI-22).
3. The system returns the file for download.

**Exceptions**
- CE1, CE2 apply.
- **E1 — Event not found:** the system returns `EVENT_NOT_FOUND`.

**Acceptance Criteria**
- AC-1: Given an event with one `PAID` order and one `EXPIRED` order, when the Organizer exports, then only the buyer of the `PAID` order is listed.
- AC-2: Given an event owned by Organizer X, when Organizer Y exports its buyer list, then the system returns `AUTH_FORBIDDEN`.

#### 3.2.15 UC-15 Assign check-in staff

| Field | Detail |
|---|---|
| Primary Actor | Organizer |
| Secondary Actors | None |
| Trigger | The Organizer adds a staff member to an event. |
| Preconditions | PRE-1 The Organizer is signed in and owns the event.<br>PRE-2 The staff member has a `STAFF` account. How `STAFF` accounts are created is open (OI-18). |
| Postconditions | POST-1 (success) The `STAFF` account is assigned to the event.<br>POST-2 (failure) No assignment changes. |
| Business Rules | BR-15 |
| Related NFRs | NFR-SEC-04 |
| Interface | `POST /api/organizer/events/{id}/staff` ; Event editor |

**Normal Flow**
1. The Organizer enters the email of a `STAFF` account and submits.
2. The system finds the `STAFF` account with this email. (see E1)
3. The system assigns the account to the event.
4. The staff member can now check in tickets for this event (UC-16).

Removing an assignment is open (OI-18).

**Exceptions**
- CE1, CE2 apply.
- **E1 — Staff account not found:** no `STAFF` account has this email. The system returns `STAFF_USER_NOT_FOUND`.
- **E2 — Event not found:** the system returns `EVENT_NOT_FOUND`.

**Acceptance Criteria**
- AC-1: Given a `STAFF` account assigned to event E, when the staff member checks in a valid ticket of E, then the check-in succeeds.
- AC-2: Given the email of a `BUYER` account, when the Organizer assigns it, then the system returns `STAFF_USER_NOT_FOUND`.

#### 3.2.16 UC-16 Check in a ticket

| Field | Detail |
|---|---|
| Primary Actor | Check-in Staff |
| Secondary Actors | None |
| Trigger | The Check-in Staff scans a QR code or types a ticket code. |
| Preconditions | PRE-1 The Check-in Staff is signed in with role `STAFF`. |
| Postconditions | POST-1 (success) The ticket is `USED`, with check-in time and staff member recorded.<br>POST-2 (failure) The ticket is unchanged. |
| Business Rules | BR-13, BR-14, BR-15 |
| Related NFRs | NFR-COR-08 |
| Interface | `POST /api/checkin` ; Check-in |

**Normal Flow**
1. The Check-in Staff scans the QR code with the camera or types the ticket code.
2. The system finds the ticket by code. (see E1)
3. The system checks that the Check-in Staff is assigned to the ticket's event (BR-15). (see E2)
4. The system changes the ticket from `VALID` to `USED`, only if it is still `VALID` (BR-14), and records the time and the staff member. (see E3, E4)
5. The system shows success with the event name and ticket type.

**Exceptions**
- CE1, CE2 apply.
- **E1 — Ticket not found:** no ticket has this code. The system returns `CHECKIN_TICKET_NOT_FOUND`.
- **E2 — Not assigned:** the Check-in Staff is not assigned to the ticket's event. The system returns `CHECKIN_NOT_ASSIGNED`.
- **E3 — Already used:** the ticket is `USED`, including when another check-in won a race. The system returns `CHECKIN_ALREADY_USED`.
- **E4 — Void ticket:** the ticket is `VOID`. The system returns `CHECKIN_TICKET_VOID`.

**Acceptance Criteria**
- AC-1: Given a `VALID` ticket, when it is scanned, then it becomes `USED`; when it is scanned again, then the system returns `CHECKIN_ALREADY_USED`.
- AC-2: Given two Check-in Staff scanning the same `VALID` ticket at the same moment, then exactly one receives success.
- AC-3: Given a Check-in Staff not assigned to the event, when they scan a ticket of the event, then the system returns `CHECKIN_NOT_ASSIGNED` and the ticket stays `VALID`.

#### 3.2.17 UC-17 Approve an organizer

| Field | Detail |
|---|---|
| Primary Actor | Admin |
| Secondary Actors | None |
| Trigger | The Admin approves a pending organizer application. |
| Preconditions | PRE-1 The Admin is signed in with role `ADMIN`. |
| Postconditions | POST-1 (success) The application is approved, with approval time and Admin recorded.<br>POST-2 (failure) The application is unchanged. |
| Business Rules | BR-02 |
| Related NFRs | NFR-SEC-04 |
| Interface | `GET /api/admin/organizers?status=pending`, `POST /api/admin/organizers/{id}/approve` ; Admin organizers |

**Normal Flow**
1. The Admin opens the list of pending applications.
2. The system returns each pending application with account email and organization name.
3. The Admin approves one application.
4. The system checks that the application is pending. (see E1)
5. The system records the approval time and the approving Admin. The Organizer can now publish events (BR-02).

Rejecting an application is open (OI-17).

**Exceptions**
- CE1, CE2 apply.
- **E1 — Not pending:** the application does not exist or is already approved. The system returns `ORGANIZER_NOT_PENDING` and changes nothing.

**Acceptance Criteria**
- AC-1: Given a pending application, when the Admin approves it, then the Organizer can publish an event.
- AC-2: Given an approved application, when the Admin approves it again, then the system returns `ORGANIZER_NOT_PENDING` and the original approval time is kept.

#### 3.2.18 UC-18 Lock a user account

| Field | Detail |
|---|---|
| Primary Actor | Admin |
| Secondary Actors | None |
| Trigger | The Admin locks an account suspected of abuse. |
| Preconditions | PRE-1 The Admin is signed in with role `ADMIN`. |
| Postconditions | POST-1 (success) The account is `LOCKED`.<br>POST-2 (failure) The account is unchanged. |
| Business Rules | BR-01 |
| Related NFRs | NFR-SEC-04 |
| Interface | `POST /api/admin/users/{id}/lock` ; Admin users |

**Normal Flow**
1. The Admin selects an account. How the Admin finds accounts is open (OI-19).
2. The Admin chooses to lock it.
3. The system checks that the account exists. (see E1)
4. The system sets the account status to `LOCKED`. The account can no longer sign in or place orders (BR-01).

The effect on active sessions and existing holds, and unlocking, are open (OI-19).

**Exceptions**
- CE1, CE2 apply.
- **E1 — Account not found:** the system returns `USER_NOT_FOUND`.

**Acceptance Criteria**
- AC-1: Given a locked account, when its owner signs in, then the system returns `AUTH_ACCOUNT_LOCKED`.
- AC-2: Given a Buyer with a valid access token whose account is then locked, when the Buyer submits an order, then the system returns `AUTH_ACCOUNT_LOCKED`.
- AC-3: Given an unknown account ID, when the Admin locks it, then the system returns `USER_NOT_FOUND`.

#### 3.2.19 UC-19 View system health

| Field | Detail |
|---|---|
| Primary Actor | Admin |
| Secondary Actors | None |
| Trigger | The Admin opens the system health page. |
| Preconditions | PRE-1 The Admin is signed in with role `ADMIN`. |
| Postconditions | POST-1 (success) The Admin sees the health status.<br>POST-2 (failure) Nothing is shown. |
| Business Rules | None |
| Related NFRs | NFR-OBS-02 |
| Interface | `GET /api/admin/health` ; Admin health |

**Normal Flow**
1. The Admin opens the system health page.
2. The system returns the health status of the application and its dependencies. The exact content is open (OI-27).

**Exceptions**
- CE1, CE2 apply.

**Acceptance Criteria**
- AC-1: Given a Buyer, when the Buyer requests the health page, then the system returns `AUTH_FORBIDDEN`.
- AC-2: Given the inventory cache is stopped, when the Admin opens the health page, then it reports the inventory cache as down (subject to OI-27).

### 3.3 System Functions (no human trigger)

The Scheduler triggers these functions. With several instances running, each timed function must run on one instance at a time (NFR-AVL-01).

| ID | Function | Trigger | Description | Business Rules |
|---|---|---|---|---|
| SF-01 | Open ticket sales at the scheduled time | Timer: when `sale_starts_at` is reached. Maximum delay is TBD (OI-13). | Changes each `PUBLISHED` event whose `sale_starts_at` has passed to `ON_SALE`, only if it is still `PUBLISHED`. Loads the remaining quantity of its ticket types into the inventory cache. **Rerun:** idempotent; the conditional change succeeds once and the cache is set from the database again. | BR-03 |
| SF-02 | Admit the next waiting-room batch | Timer: every admission interval (TBD, OI-03). | For each event with a queue, takes the next K Buyers in join order (K is TBD, OI-03), issues each a pass token valid for 10 minutes, and removes them from the queue. **Rerun:** not idempotent; a second run in the same interval admits a second batch. Sales stay correct because every order still passes BR-04 and the inventory check. | BR-05 |
| SF-03 | Expire unpaid orders | Timer: every 30 seconds. | Changes each `PENDING_PAYMENT` order whose `expires_at` has passed to `EXPIRED`, only if it is still `PENDING_PAYMENT`. Releases the hold of each order it changed. **Rerun:** idempotent; an order already changed is skipped, so a hold is released once. Whether other "stuck" orders need a function is open (OI-24). | BR-06, BR-08, BR-09 |
| SF-04 | Relay outbox events to the message queue | Timer: periodic. | Publishes each recorded, unsent message (`OrderPaid`) to the message broker and marks it sent. A failed publish is retried on the next run. **Rerun:** not idempotent; a message can be published more than once. Consumers must be idempotent (SF-05). | None |
| SF-05 | Issue tickets and send the ticket email | Message: `OrderPaid`. | Creates one `VALID` ticket with a random unique code per purchased unit, then sends one email with the QR codes through the Email Service. On error the message is retried; after the retry limit it goes to a dead-letter queue. **Rerun:** idempotent by order ID; if tickets exist for the order, no tickets are created. Email resend in that case is open (OI-30). | BR-13 |
| SF-06 | Reconcile cached inventory with the database | Timer: every few minutes (interval set in design). | Compares the remaining quantity in the inventory cache with the database for each `ON_SALE` ticket type. On mismatch, logs a warning and sets the cache from the database. **Rerun:** idempotent. | None |
| SF-07 | Load cached inventory on startup | Instance startup. | Loads the remaining quantity of every `ON_SALE` ticket type from the database into the inventory cache. **Rerun:** idempotent; it overwrites the cache with database values. | None |

### 3.4 Authorization Matrix

An empty cell means no access; the system returns `AUTH_FORBIDDEN` (or `AUTH_UNAUTHENTICATED` for a Guest). Whether non-`BUYER` roles can buy tickets is open (OI-17).

| Capability / Endpoint | Guest | BUYER | ORGANIZER | STAFF | ADMIN | Notes |
|---|---|---|---|---|---|---|
| Browse events (UC-01): `GET /api/events`, `GET /api/events/{id}` | ✓ | ✓ | ✓ | ✓ | ✓ | `DRAFT` events hidden |
| Register (UC-02): `POST /api/auth/register` | ✓ | | | | | |
| Sign in (UC-03): `POST /api/auth/login`, `.../refresh` | ✓ | ✓ | ✓ | ✓ | ✓ | `LOCKED` accounts rejected |
| Sign out (UC-03): `POST /api/auth/logout` | | ✓ | ✓ | ✓ | ✓ | |
| Join waiting room, read status (UC-04) | | ✓ | | | | |
| Place, read, pay, cancel orders (UC-05, UC-06, UC-07) | | ✓ | | | | Own orders only |
| Mock gateway page (UC-06): `GET /api/mock-gateway/{orderId}` | | ✓ | | | | Own orders only; mock gateway only |
| View my tickets (UC-08): `GET /api/me/tickets` | | ✓ | | | | Own tickets only |
| Payment notification (UC-09): `POST /api/payments/{provider}/ipn` | | | | | | Payment Gateway only; authenticated by signature, not by account |
| Apply for organizer account (UC-10) | | OI-17 | OI-17 | | | Account type open |
| Create and edit events and ticket types (UC-11) | | | ✓ | | | Own events only |
| Publish, pause, resume (UC-12) | | | ✓ | | | Own events; approved Organizer (BR-02) |
| Sales dashboard (UC-13), buyer list (UC-14), staff assignment (UC-15) | | | ✓ | | | Own events only |
| Check in (UC-16): `POST /api/checkin` | | | | ✓ | | Assigned events only (BR-15) |
| Approve organizers (UC-17), lock accounts (UC-18), system health (UC-19) | | | | | ✓ | |

---

## 4. Data Requirements

### 4.1 Domain Model

Figure 3 shows the main entities and their relationships.

```mermaid
erDiagram
    User ||--o| OrganizerProfile : "applies with"
    User ||--o{ Event : "organizes"
    Event ||--o{ TicketType : "offers"
    User ||--o{ Order : "places"
    Event ||--o{ Order : "is ordered in"
    Order ||--|{ OrderItem : "contains"
    TicketType ||--o{ OrderItem : "is priced in"
    Order ||--o{ Payment : "is paid by"
    Order ||--o{ Ticket : "issues"
    TicketType ||--o{ Ticket : "is type of"
    Event ||--o{ EventStaff : "is staffed by"
    User ||--o{ EventStaff : "is assigned as"
    User |o--o{ Ticket : "checks in"
```

*Figure 3. Domain model*

| Entity | Description | Key attributes | Invariants |
|---|---|---|---|
| User | An account of any human actor. | email, password hash, role (`BUYER`, `ORGANIZER`, `STAFF`, `ADMIN`), status (`ACTIVE`, `LOCKED`) | Email is unique. The password is stored only as a one-way hash. |
| OrganizerProfile | An organizer application and its approval. | organization name, approval time, approving Admin | At most one per User. Approval time and approving Admin are both set or both empty. |
| Event | A show with a sale window. | name, venue, start time, sale start time, sale end time, `max_per_user`, status | Status follows 4.2.2. `max_per_user` is a positive integer. |
| TicketType | A class of ticket for one Event. | name, price, total quantity, reserved quantity | 0 ≤ reserved quantity ≤ total quantity. Reserved quantity = sum of item quantities of this type in `PENDING_PAYMENT` and `PAID` orders. |
| Order | A Buyer's purchase for one Event. | status, total, `expires_at`, idempotency key | All items belong to the order's Event. Total = Σ quantity × unit price. Idempotency key is unique per User. Status follows 4.2.1. For each User and Event, the quantity in `PENDING_PAYMENT` and `PAID` orders ≤ `max_per_user`. |
| OrderItem | One ticket type and quantity in an Order. | quantity, unit price | Quantity is positive. Unit price is fixed when the order is created. |
| Payment | One payment notification result from the Payment Gateway. | provider, gateway transaction ID, amount, status, raw notification, received time | Gateway transaction ID is unique. |
| Ticket | One admission for one person. | code, status (`VALID`, `USED`, `VOID`), check-in time, checking-in Staff | Code is random and unique. Check-in time and Staff are set if and only if status is `USED`. The number of tickets of an order equals the total quantity of its items. |
| EventStaff | Assignment of a `STAFF` User to an Event. | event, user | The User has role `STAFF`. One assignment per User and Event. |

### 4.2 State Machines

Any transition not listed in a table below is forbidden. Every transition is a conditional change: it succeeds only if the entity is still in the "From" state.

#### 4.2.1 Order

Figure 4 shows the order lifecycle.

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT : Buyer reserves tickets (UC-05)
    PENDING_PAYMENT --> PAID : success notification (UC-09)
    PENDING_PAYMENT --> FAILED : failure notification (UC-09)
    PENDING_PAYMENT --> EXPIRED : hold expires (SF-03)
    PENDING_PAYMENT --> CANCELLED : Buyer cancels (UC-07)
    EXPIRED --> NEEDS_REFUND : success notification (UC-09)
    PAID --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
    NEEDS_REFUND --> [*]
```

*Figure 4. Order lifecycle*

| From | Event | Guard | To | Side effects |
|---|---|---|---|---|
| (none) | Buyer reserves tickets (UC-05) | Event `ON_SALE`; valid pass token; per-user limit and remaining quantity allow it | `PENDING_PAYMENT` | Reserve quantity; set `expires_at` = now + hold duration |
| `PENDING_PAYMENT` | Success notification (UC-09) | Order still `PENDING_PAYMENT` | `PAID` | Record payment; record `OrderPaid` |
| `PENDING_PAYMENT` | Failure notification (UC-09) | Order still `PENDING_PAYMENT` | `FAILED` | Record payment; release hold (BR-09). Retry is open (OI-15). |
| `PENDING_PAYMENT` | Hold expires (SF-03) | Now ≥ `expires_at`; order still `PENDING_PAYMENT` | `EXPIRED` | Release hold |
| `PENDING_PAYMENT` | Buyer cancels (UC-07) | Order still `PENDING_PAYMENT` | `CANCELLED` | Release hold |
| `EXPIRED` | Success notification (UC-09) | Order still `EXPIRED` | `NEEDS_REFUND` | Record payment; no tickets; Admin refunds outside the system (BR-12) |

`PAID`, `FAILED`, `CANCELLED` and `NEEDS_REFUND` are final. A success notification for a `CANCELLED` or `FAILED` order is open (OI-15).

**Races:**
- **Payment vs expiry:** the success notification and SF-03 both try to leave `PENDING_PAYMENT`. The first conditional change wins. A notification that arrives after `expires_at` but before SF-03 runs wins and the order becomes `PAID`. If SF-03 wins, the notification then moves the order to `NEEDS_REFUND` (NFR-COR-05).
- **Payment vs cancel:** the first conditional change wins. If cancel wins, see OI-15.
- **Duplicate notifications:** the unique gateway transaction ID lets only one be recorded (BR-11, NFR-COR-04).

#### 4.2.2 Event

Figure 5 shows the event lifecycle.

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Organizer creates event (UC-11)
    DRAFT --> PUBLISHED : Organizer publishes (UC-12)
    PUBLISHED --> ON_SALE : sale start time reached (SF-01)
    ON_SALE --> PAUSED : Organizer pauses (UC-12)
    PAUSED --> ON_SALE : Organizer resumes (UC-12)
    ON_SALE --> ENDED : trigger TBD (OI-13)
    PAUSED --> ENDED : trigger TBD (OI-13)
    ENDED --> [*]
```

*Figure 5. Event lifecycle*

| From | Event | Guard | To | Side effects |
|---|---|---|---|---|
| (none) | Organizer creates event (UC-11) | Organizer signed in | `DRAFT` | None |
| `DRAFT` | Organizer publishes (UC-12) | Organizer approved (BR-02, OI-08); other checks TBD (OI-14) | `PUBLISHED` | Event becomes publicly visible |
| `PUBLISHED` | Sale start time reached (SF-01) | Now ≥ `sale_starts_at` | `ON_SALE` | Load remaining quantities into the inventory cache |
| `ON_SALE` | Organizer pauses (UC-12) | None | `PAUSED` | New orders rejected (BR-03); existing holds per OI-01 |
| `PAUSED` | Organizer resumes (UC-12) | TBD (OI-13) | `ON_SALE` | New orders accepted |
| `ON_SALE` | TBD (OI-13) | TBD (OI-13) | `ENDED` | New orders rejected |
| `PAUSED` | TBD (OI-13) | TBD (OI-13) | `ENDED` | None |

`ENDED` is final.

**Races:**
- **Pause vs order placement:** an order whose status check passed before the pause committed is created; after that it is an existing hold (OI-01).
- **Resume vs end:** depends on OI-13.

#### 4.2.3 Ticket

Figure 6 shows the ticket lifecycle.

```mermaid
stateDiagram-v2
    [*] --> VALID : tickets issued for a PAID order (SF-05)
    VALID --> USED : checked in (UC-16)
    VALID --> VOID : trigger TBD (OI-20)
    USED --> [*]
    VOID --> [*]
```

*Figure 6. Ticket lifecycle*

| From | Event | Guard | To | Side effects |
|---|---|---|---|---|
| (none) | `OrderPaid` consumed (SF-05) | No tickets exist for the order | `VALID` | Ticket email sent |
| `VALID` | Check-in (UC-16) | Staff assigned to the event; ticket still `VALID` | `USED` | Record check-in time and Staff |
| `VALID` | TBD (OI-20) | TBD (OI-20) | `VOID` | None |

`USED` and `VOID` are final.

**Races:**
- **Two check-ins of the same ticket:** the first conditional change wins; the other receives `CHECKIN_ALREADY_USED` (NFR-COR-08).

#### 4.2.4 User Account

Figure 7 shows the account status lifecycle.

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : registration (UC-02)
    ACTIVE --> LOCKED : Admin locks (UC-18)
```

*Figure 7. User account lifecycle*

| From | Event | Guard | To | Side effects |
|---|---|---|---|---|
| (none) | Registration (UC-02) | Email not taken | `ACTIVE` | None |
| `ACTIVE` | Admin locks (UC-18) | None | `LOCKED` | Sign-in and ordering rejected (BR-01); other effects per OI-19 |

Unlocking (`LOCKED` → `ACTIVE`) is open (OI-19).

### 4.3 Data Retention and Privacy

- **Personal data stored:** account email; organization name of Organizers; order, payment and ticket history per Buyer; check-in time and staff member per ticket; the raw payment notification.
- **Passwords:** stored only as a one-way hash (NFR-SEC-05).
- **Who sees what:**
  - A Buyer sees only their own orders and tickets.
  - An Organizer sees sales figures and the buyer list of their own events only. The buyer list columns are open (OI-22).
  - Check-in Staff see the check-in result of tickets for their assigned events only.
  - The Admin sees accounts and organizer applications.
- **Retention period:** not decided (OI-22).
- **Demo:** the public demo uses seed data and demo accounts for Buyer, Organizer and Check-in Staff.

---

## 5. Consistency and Concurrency Requirements

These requirements apply to inventory strategies v1 and v2. v0 exists only to show the failure in the benchmark (7.1). Each row has a test in section 10.

| ID | Situation | Required outcome |
|---|---|---|
| NFR-COR-01 | 1,000 concurrent order requests for a ticket type with 100 tickets. | Exactly 100 tickets are reserved. Every other request receives `ORDER_SOLD_OUT`. Reserved quantity never exceeds total quantity. |
| NFR-COR-02 | 5,000 Buyers compete for 500 tickets through the waiting room. | Exactly 500 tickets are sold. No Buyer holds or buys more than `max_per_user`. |
| NFR-COR-03 | One Buyer sends 20 parallel order requests for the same event. | The Buyer's held plus bought quantity never exceeds `max_per_user`. Requests beyond the limit receive `ORDER_LIMIT_EXCEEDED`. |
| NFR-COR-04 | 5 identical payment notifications arrive in parallel. | 1 payment record. The order becomes `PAID` once. 1 set of tickets is issued. |
| NFR-COR-05 | A success notification and SF-03 process the same order at the same moment. | Exactly one transition from `PENDING_PAYMENT` wins. The order ends either `PAID` with tickets, or `EXPIRED`/`NEEDS_REFUND` without tickets and with its hold released once. |
| NFR-COR-06 | A Buyer resends `POST /api/orders` with the same idempotency key. | The system returns the existing order. Quantity is reserved once. |
| NFR-COR-07 | The ticket-issuing consumer receives the same `OrderPaid` message twice. | Tickets for the order are issued once. |
| NFR-COR-08 | Two check-in requests for the same `VALID` ticket arrive at the same moment. | Exactly one succeeds. The other receives `CHECKIN_ALREADY_USED`. |

---

## 6. External Interface Requirements

### 6.1 User Interfaces

| Screen | Actor | Purpose | Use cases |
|---|---|---|---|
| Event list | Buyer | List events open to the public. | UC-01 |
| Event detail | Buyer | Show event, ticket types and prices; join the waiting room. | UC-01, UC-04 |
| Register | Buyer | Create an account. | UC-02 |
| Sign in | All human actors | Sign in. | UC-03 |
| Waiting room | Buyer | Show queue position; hand over to checkout when admitted. | UC-04 |
| Checkout | Buyer | Choose ticket types and quantities, see the hold countdown, pay or cancel. | UC-05, UC-06, UC-07 |
| Mock gateway | Buyer | Simulate payment with "Success" and "Fail" buttons. | UC-06 |
| Payment result | Buyer | Show the order status held by the system. | UC-06 |
| My tickets | Buyer | List tickets with QR codes. | UC-08 |
| Organizer application | Organizer | Submit and track an organizer application. | UC-10 |
| Event editor | Organizer | Create and edit events and ticket types; publish, pause, resume; assign staff. | UC-11, UC-12, UC-15 |
| Sales dashboard | Organizer | Show live sales figures; export the buyer list. | UC-13, UC-14 |
| Check-in | Check-in Staff | Scan a QR code with the camera or type a ticket code; show the result. | UC-16 |
| Admin organizers | Admin | List and approve pending applications. | UC-17 |
| Admin users | Admin | Find and lock accounts. | UC-18 |
| Admin health | Admin | Show system health. | UC-19 |

### 6.2 API Conventions

- **Base path:** every endpoint starts with `/api`. The MVP has no version segment.
- **Errors:** every error response uses Problem Details (RFC 9457) and carries the error code from section 9 in a `code` member.
- **Authentication:** endpoints that need sign-in take an access token in the `Authorization` header.
- **Required headers on `POST /api/orders`:** an idempotency key (`Idempotency-Key`) and the pass token. The pass token header name is set in the OpenAPI document.
- **Tracing:** each request gets a request ID that appears in every log line written for it (NFR-OBS-01).
- **Detailed API docs:** an OpenAPI document generated from the code. This SRS lists only the main endpoints per use case.

### 6.3 External Systems

| System | Direction | Protocol | Contract requirements |
|---|---|---|---|
| Payment Gateway | Outbound and inbound | HTTPS redirect of the Buyer's browser to the gateway and back; server-to-server payment notification | The system must verify the signature of every notification. It must handle duplicate, late and out-of-order notifications (UC-09). It must acknowledge in the response format the gateway defines. VNPay sandbox inclusion is open (OI-09); the mock gateway uses the same contract shape. |
| Email Service | Outbound | SMTP | Ticket emails must be sent outside the purchase transaction. A failed send must be retried, then moved to the dead-letter queue (SF-05). |
| Human Verification Service | Outbound | HTTPS server-side token verification | The system must verify the token on every waiting-room join. A failed or missing verification must reject the join (UC-04). |

### 6.4 Asynchronous Messages

| Message | Producer | Consumer | Delivery guarantee required | Idempotency key |
|---|---|---|---|---|
| `OrderPaid` | UC-09, recorded in the outbox in the same transaction as the `PAID` change, relayed by SF-04 | SF-05 | At least once. After the retry limit, the message goes to a dead-letter queue. | Order ID |

---

## 7. Quality Attributes

NFR-COR-01 to NFR-COR-08 are in section 5.

| ID | Category | Requirement | Target | Verification |
|---|---|---|---|---|
| NFR-PERF-01 | Performance | Event list and event detail respond within a target p95 under sustained read load, measured before and after caching. | p95 TBD (OI-07). Both values are recorded in `docs/benchmark.md`. | Load scenario S4 |
| NFR-CAP-01 | Capacity | Holds abandoned by Buyers return to sale and are bought by other Buyers. | With 30% of Buyers holding and abandoning, every abandoned ticket is released and the event sells out with no overselling. | Load scenario S3 |
| NFR-AVL-01 | Availability / Resilience | With several instances, each timed system function (SF-01, SF-02, SF-03, SF-04, SF-06) runs on one instance at a time. A duplicate run still leaves data correct. | 2 instances: 0 overlapping runs; forced duplicate run of SF-03 releases each hold once. | Integration test |
| NFR-AVL-02 | Availability / Resilience | After the inventory cache restarts, inventory is reloaded from the database, and reconciliation corrects drift. | After a cache restart, cached remaining quantities equal database values within one SF-06 interval. | Integration test with the cache container restarted |
| NFR-AVL-03 | Availability / Resilience | Sending email never blocks or fails a purchase. | With the Email Service stopped, payment notifications complete and orders become `PAID`; tickets are issued and the email is sent after the Email Service returns. | Integration test with the mail container stopped |
| NFR-AVL-04 | Availability / Resilience | Ordering behavior when the inventory cache is unavailable. | TBD (OI-02) | Integration test with the cache container stopped |
| NFR-SEC-01 | Security | The system rate-limits requests per IP and per account. | Thresholds TBD (OI-07). Requests above the limit receive `RATE_LIMIT_EXCEEDED`; Buyers under the limit are unaffected. | Integration test; load scenario with a flooding client |
| NFR-SEC-02 | Security | Every waiting-room join passes human verification. | 100% of joins without a valid verification token are rejected with `WAITING_ROOM_HUMAN_CHECK_FAILED`. | Integration test with a stubbed verification service |
| NFR-SEC-03 | Security | Every payment notification has a verified signature. | 100% of notifications with a missing or wrong signature are rejected with `PAYMENT_SIGNATURE_INVALID` and change no data. | Unit test of signature verification; integration test |
| NFR-SEC-04 | Security | The server enforces the authorization matrix (3.4) on every request, independent of the frontend. | Every denied cell in 3.4 returns `AUTH_FORBIDDEN` or `AUTH_UNAUTHENTICATED`. | Integration test per row of 3.4 |
| NFR-SEC-05 | Security | Passwords are stored only as a salted one-way hash. | 0 plaintext passwords in the database. | Integration test reading the stored value |
| NFR-OBS-01 | Observability | Every log line carries the request ID of the request that caused it. | 100% of log lines written during a request contain its request ID. | Manual check of logs during a load test |
| NFR-OBS-02 | Observability | Each instance exposes metrics in Prometheus format, including HTTP request count and latency. | Prometheus scrapes every instance in `compose.loadtest.yml`; latency per endpoint is visible on the dashboard. | Manual check of the dashboard |
| NFR-MNT-01 | Maintainability | CI runs all automated tests, including those with real database, cache and broker containers, on every pull request. A red CI run blocks merging. | 100% of pull requests to `main` have a green CI run before merge. | GitHub Actions branch protection |
| NFR-USE-01 | Usability | The waiting-room screen shows an up-to-date queue position. | The position refreshes at least every 5 seconds (local runs). | Manual check; browser network log |
| NFR-USE-02 | Usability | The sales dashboard updates without a page reload. | Maximum delay from an order becoming `PAID` to the dashboard update: TBD (OI-23). | Manual check |

Category codes: COR (correctness, section 5), PERF, CAP, AVL, SEC, OBS, MNT, USE.

### 7.1 Test Environment for Measurements

- **Where:** a team member's laptop, with `compose.loadtest.yml`: 2 backend instances behind a load balancer, PostgreSQL, Redis, the message broker, Prometheus and Grafana. The load generator runs on the same machine.
- **What is recorded with every result in `docs/benchmark.md`:** CPU, RAM and OS of the machine; number of backend instances; inventory strategy (v0, v1 or v2); scenario; tickets sold; errors; p95; requests per second.
- **Strategies compared:** v0 (read then write, deliberately wrong), v1 (conditional update in the database), v2 (atomic script in the inventory cache).
- **Scenarios:** S1 ticket rush (NFR-COR-02), S2 webhook storm (NFR-COR-04), S3 expiry (NFR-CAP-01), S4 event browsing (NFR-PERF-01).
- **The online demo is never measured.** Free tiers are slow and rate-limited; their numbers do not represent the system and differ from local results.

---

## 8. Business Rules

| ID | Rule | Rationale | Referenced by |
|---|---|---|---|
| BR-01 | A `LOCKED` account must not be able to sign in or place orders. | Lets the Admin stop abusive accounts (MC-02). | UC-03, UC-05, UC-18 |
| BR-02 | An Organizer must be approved by an Admin before publishing an event. **Inferred from the plan; awaiting confirmation (OI-08).** | Stops fake organizers from selling tickets. | UC-10, UC-12, UC-17 |
| BR-03 | An order must be placed only when the event is `ON_SALE`. | Sales happen only inside the sale window and not while paused. | UC-05, UC-12, SF-01 |
| BR-04 | A Buyer must hold or buy at most `max_per_user` tickets per event, summed over all ticket types. Held tickets count toward the limit. Parameter: `max_per_user`, set per event by the Organizer. | Limits hoarding by one account (MC-02). | UC-05, UC-11 |
| BR-05 | A Buyer must present a valid pass token for the event to place an order. A pass token is valid for 10 minutes after it is issued. Parameter: `waiting-room.pass-ttl` = 10 min. | Only admitted Buyers reach the order step (MC-06). | UC-04, UC-05, SF-02 |
| BR-06 | A new order must start in `PENDING_PAYMENT` and expire 10 minutes after creation. Parameter: `order.hold-duration` = 10 min. | Bounds how long unpaid tickets are blocked (MC-03). | UC-05, SF-03 |
| BR-07 | The unit price of each ticket type must be fixed into the order when the order is created. Later price changes must not alter existing orders. | The Buyer pays the price shown at order time. | UC-05, UC-11 |
| BR-08 | Order status must change only by the transitions in 4.2.1. Every transition must succeed only if the order is still in the expected status. | Settles races between payment, expiry and cancel. | UC-06, UC-07, UC-09, SF-03 |
| BR-09 | When an order leaves `PENDING_PAYMENT` for `EXPIRED`, `CANCELLED` or `FAILED`, its quantity must return to the remaining quantity and to the Buyer's per-user count, exactly once. | Reserved quantity counts only held and sold tickets. | UC-07, UC-09, SF-03 |
| BR-10 | Order status must become `PAID` only through a payment notification with a verified signature. The payment result page must only read status. | The Buyer's redirect can be forged; the notification is signed (MC-04). | UC-06, UC-09 |
| BR-11 | One gateway transaction ID must create exactly one payment record. | Duplicate notifications must not cause double effects (MC-04). | UC-09 |
| BR-12 | A success notification for an order that is already `EXPIRED` must move the order to `NEEDS_REFUND`. The Admin handles the refund outside the system. How the Admin finds these orders is open (OI-21). | Money arrived but the tickets were released; refunds are out of scope. | UC-09 |
| BR-13 | Each purchased unit must produce one ticket with a random, unique code. | Codes must not be guessable (MC-05). | UC-08, UC-16, SF-05 |
| BR-14 | A ticket must be checked in at most once (`VALID` → `USED`). | One ticket admits one person (MC-05). | UC-16 |
| BR-15 | Check-in Staff must check in only tickets of events they are assigned to. | Limits staff to their own gate. | UC-15, UC-16 |

---

## 9. Messages and Error Codes

| Code | HTTP | Message (shown to user) | Trigger | Related |
|---|---|---|---|---|
| `VALIDATION_FAILED` | 400 | "Some fields are invalid. Check the highlighted fields and try again." | Input fails validation. | UC-02 E1, UC-05 E5, UC-10 E1, UC-11 E1 |
| `AUTH_UNAUTHENTICATED` | 401 | "Please sign in to continue." | No valid access token, or invalid refresh token. | CE1, UC-03 E3, UC-08 E1 |
| `AUTH_INVALID_CREDENTIALS` | 401 | "Email or password is incorrect." | Sign-in with unknown email or wrong password. | UC-03 E1 |
| `AUTH_FORBIDDEN` | 403 | "You do not have permission to do this." | Role or ownership not allowed by 3.4. | CE2, UC-11, UC-13, UC-14, UC-19 |
| `AUTH_ACCOUNT_LOCKED` | 403 | "This account is locked. Contact support." | Locked account signs in, renews or orders. | UC-03 E2, UC-05 E1, UC-18, BR-01 |
| `AUTH_EMAIL_TAKEN` | 409 | "An account with this email already exists. Sign in instead." | Registration with a used email. | UC-02 E2 |
| `RATE_LIMIT_EXCEEDED` | 429 | "Too many requests. Wait a moment and try again." | Rate limit exceeded. | CE3, UC-04 step 2, UC-05 step 2, NFR-SEC-01 |
| `SERVICE_UNAVAILABLE` | 503 | "The service is busy. Try again in a moment." | Inventory cache or queue store unavailable. | UC-04 E5, UC-05 E8, OI-02 |
| `INTERNAL_ERROR` | 500 | "Something went wrong. Try again." | Unexpected failure. | CE4, UC-05 E9 |
| `EVENT_NOT_FOUND` | 404 | "This event does not exist." | Event missing, or `DRAFT` for the public. | UC-01 E1, UC-04 E2, UC-11 E2, UC-12 E3, UC-13 E1, UC-14 E1, UC-15 E2 |
| `EVENT_NOT_ON_SALE` | 409 | "Tickets for this event are not on sale right now." | Order or join when the event does not accept it. | UC-04 E3, UC-05 E4, BR-03 |
| `EVENT_INVALID_STATE` | 409 | "This action is not allowed in the event's current status." | Publish, pause or resume from a wrong status. | UC-12 E2 |
| `ORGANIZER_NOT_APPROVED` | 403 | "Your organizer account is waiting for approval." | Unapproved Organizer publishes. | UC-12 E1, UC-10 AC-3, BR-02 |
| `ORGANIZER_APPLICATION_EXISTS` | 409 | "You have already applied." | Second application. | UC-10 E2 |
| `ORGANIZER_NOT_PENDING` | 409 | "This application is not waiting for approval." | Approving a missing or approved application. | UC-17 E1 |
| `WAITING_ROOM_HUMAN_CHECK_FAILED` | 403 | "We could not verify you are human. Try again." | Human verification fails. | UC-04 E1, NFR-SEC-02 |
| `WAITING_ROOM_NOT_IN_QUEUE` | 404 | "You are not in the waiting room for this event. Join again." | Status request without a place in the queue. | UC-04 E4 |
| `WAITING_ROOM_PASS_INVALID` | 403 | "Your turn has expired or is invalid. Join the waiting room again." | Missing, expired or wrong-event pass token. | UC-05 E3, BR-05 |
| `ORDER_IDEMPOTENCY_KEY_MISSING` | 400 | "The request is missing required information. Reload the page and try again." | `POST /api/orders` without an idempotency key. | UC-05 E2 |
| `ORDER_LIMIT_EXCEEDED` | 409 | "You have reached the ticket limit for this event." | Request exceeds `max_per_user`. | UC-05 E6, BR-04 |
| `ORDER_SOLD_OUT` | 409 | "Not enough tickets left. Choose a smaller quantity or another ticket type." | Remaining quantity too low. | UC-05 E7 |
| `ORDER_NOT_FOUND` | 404 | "This order does not exist." | Order missing or owned by another Buyer. | UC-06 E1, UC-07 E1 |
| `ORDER_EXPIRED` | 409 | "Your hold has expired. Start a new order." | Payment requested for an expired order. | UC-06 E2, BR-06 |
| `ORDER_INVALID_STATE` | 409 | "This order can no longer be changed." | Pay or cancel an order not in `PENDING_PAYMENT`. | UC-06 E3, UC-07 E2, BR-08 |
| `PAYMENT_SIGNATURE_INVALID` | Per gateway contract (6.3) | — (not shown to users) | Notification signature missing or wrong. | UC-09 E1, BR-10, NFR-SEC-03 |
| `PAYMENT_UNKNOWN_ORDER` | Per gateway contract (6.3) | — (not shown to users) | Notification for an unknown order. | UC-09 E2 |
| `STAFF_USER_NOT_FOUND` | 404 | "No staff account uses this email." | Assigning a non-`STAFF` or unknown email. | UC-15 E1 |
| `CHECKIN_TICKET_NOT_FOUND` | 404 | "Ticket not found. Check the code." | Unknown ticket code. | UC-16 E1 |
| `CHECKIN_NOT_ASSIGNED` | 403 | "You are not assigned to this event." | Staff not assigned to the ticket's event. | UC-16 E2, BR-15 |
| `CHECKIN_ALREADY_USED` | 409 | "This ticket has already been used." | Ticket is `USED`. | UC-16 E3, BR-14, NFR-COR-08 |
| `CHECKIN_TICKET_VOID` | 409 | "This ticket is void." | Ticket is `VOID`. | UC-16 E4 |
| `USER_NOT_FOUND` | 404 | "This account does not exist." | Admin locks an unknown account. | UC-18 E1 |

---

## 10. Traceability Matrix

No test code exists yet. "Verified by" names the planned test and the plan week in which it is due. Test class names are filled in as tests are written.

| Requirement | Source (UC/SF/MC) | Business Rules | Verified by |
|---|---|---|---|
| NFR-COR-01 | UC-05 | BR-04 | Concurrency test, 1,000 threads / 100 tickets. Planned (week 2) |
| NFR-COR-02 | UC-04, UC-05, MC-01 | BR-04, BR-05 | Load scenario S1. Planned (week 5) |
| NFR-COR-03 | UC-05, MC-02 | BR-04 | Concurrency test, 20 parallel requests per Buyer. Planned (week 4) |
| NFR-COR-04 | UC-09, SF-05, MC-04 | BR-11 | Concurrency test, 5 parallel notifications (week 3); load scenario S2 (week 7). Planned |
| NFR-COR-05 | UC-09, SF-03 | BR-08, BR-09, BR-12 | Concurrency test, payment vs expiry. Planned (week 3) |
| NFR-COR-06 | UC-05 | BR-08 | Integration test, repeated idempotency key. Planned (week 3) |
| NFR-COR-07 | SF-05 | BR-13 | Integration test, duplicate `OrderPaid`. Planned (week 4) |
| NFR-COR-08 | UC-16, MC-05 | BR-14 | Concurrency test, parallel check-in. Planned (week 6) |
| NFR-PERF-01 | UC-01 | — | Load scenario S4. Planned (week 6, final in week 7) |
| NFR-CAP-01 | SF-03, MC-03 | BR-06, BR-09 | Load scenario S3. Planned (week 7) |
| NFR-AVL-01 | SF-01, SF-02, SF-03, SF-04, SF-06 | BR-09 | Integration test with 2 instances. Planned (week 3) |
| NFR-AVL-02 | SF-06, SF-07 | — | Integration test, cache restart. Planned (week 4) |
| NFR-AVL-03 | SF-05 | — | Integration test, mail container stopped. Planned (week 4) |
| NFR-AVL-04 | UC-04, UC-05 | — | Integration test, cache container stopped. Planned after OI-02 |
| NFR-SEC-01 | UC-04, UC-05, MC-01, MC-02 | — | Integration test; flooding-client scenario. Planned (week 5) |
| NFR-SEC-02 | UC-04, MC-01 | — | Integration test. Planned (week 5) |
| NFR-SEC-03 | UC-09, MC-04 | BR-10 | Unit and integration tests. Planned (week 3) |
| NFR-SEC-04 | All UCs | BR-15 | Integration test per row of 3.4. Planned (weeks 1–6, per feature) |
| NFR-SEC-05 | UC-02, UC-03 | — | Integration test. Planned (week 1) |
| NFR-OBS-01 | All UCs | — | Manual check. Planned (week 6) |
| NFR-OBS-02 | UC-19 | — | Manual check. Planned (week 6) |
| NFR-MNT-01 | — | — | GitHub Actions. Planned (week 1) |
| NFR-USE-01 | UC-04 | — | Manual check. Planned (week 5) |
| NFR-USE-02 | UC-13 | — | Manual check. Planned (week 6) |

---

## 11. Open Issues

Owner "A" or "B" follows the task split in the implementation plan. "Decide by" uses plan weeks, because the project start date is not recorded.

| ID | Question | Options | Owner | Decide by |
|---|---|---|---|---|
| OI-01 | When the Organizer pauses sales, can orders already on hold still be paid? Does the waiting room keep admitting Buyers while paused? | A: holds stay payable until they expire. B: pause cancels all holds. C: holds are frozen and their timer extended. | A + B | Before week 3 |
| OI-02 | When the inventory cache is unavailable, what does ordering do? | A: return `SERVICE_UNAVAILABLE` (503). B: fall back to the slower database path (v1). | A | Before week 4 |
| OI-03 | Waiting-room batch size K and admission interval. Is the pass token single-use, or reusable for its 10 minutes? | K and interval: numbers to measure. Pass: A single-use; B reusable until expiry. | A | Before week 5 |
| OI-04 | A cap on holds to prevent hoarding: what number, counted how? | A: `max_per_user` is enough. B: max N open `PENDING_PAYMENT` orders per Buyer. C: max N holds per IP. | A | Before week 3 |
| OI-05 | Can the Organizer change ticket quantities after sales open? | A: no. B: increase only. C: increase, or decrease down to the reserved quantity. | B | Before week 2 |
| OI-06 | Does registration require email verification? | A: no. B: yes, before the first order. C: yes, before sign-in. | B | Week 1 |
| OI-07 | Rate-limit thresholds per IP and per account, and the p95 target for S4. | Numbers to set after the first load test. | A | Before week 5 (limits), week 6 (p95) |
| OI-08 | Must an Organizer be approved by an Admin before publishing (BR-02)? | A: yes, as BR-02 states. B: no; approval only gates something else. C: no approval at all. | A + B | Week 1 |
| OI-09 | Is VNPay sandbox in the MVP, or only the mock gateway? | A: both. B: mock only; VNPay later. | A + B | Before week 3 |
| OI-10 | Project name, which also sets the repository URL. | Team chooses; check GitHub and Google for clashes. | A + B | Week 1 |
| OI-12 | Waiting-room details: can Buyers join before `sale_starts_at`? Does a Buyer who rejoins keep the original position? Is a pass token bound to the Buyer who received it? | Join: A only when `ON_SALE`; B from publish time. Rejoin: A keep position; B move to end. Binding: A bound to Buyer; B bearer token. | A | Before week 5 |
| OI-13 | Event timing: what moves an event to `ENDED` (sale end time, Organizer action, event start time)? Can a `PAUSED` event end? Can it be resumed after the sale end time? What is the maximum delay of SF-01 after `sale_starts_at`? | ENDED: A Scheduler at `sale_ends_at`; B Organizer action; C both. Delay: a number in seconds. | B | Before week 2 |
| OI-14 | Publish checks and edits after publish: date order rules (sale start < sale end ≤ event start?), at least one ticket type, which fields can change after publish, price changes, publishing after `sale_starts_at` has passed. | Rule set to agree. | B | Before week 2 |
| OI-15 | Failed and late payments: is `FAILED` final, or can the Buyer retry within the hold? What happens to a success notification for a `CANCELLED`, `FAILED` or already `PAID` order (new transaction ID)? | Retry: A final; B retry allowed until `expires_at`. Late money: A `NEEDS_REFUND`; B record only and alert the Admin. | A | Before week 3 |
| OI-16 | Amount check and currency: what if the notified amount differs from the order total? Are all prices in VND? | Mismatch: A reject; B record and move to `NEEDS_REFUND`. Currency: A VND only. | A | Before week 3 |
| OI-17 | Organizer accounts: does an Organizer register a separate account, or does a Buyer account apply and gain the role on approval? Which endpoint submits the application? Can an Admin reject? Can non-`BUYER` roles buy tickets? | A: separate registration with role `ORGANIZER`. B: Buyer applies; role changes on approval. Reject: yes / no. | B | Week 1 |
| OI-18 | How are `STAFF` and `ADMIN` accounts created? Can an Organizer remove a staff assignment? | Creation: A seed data only; B Organizer creates staff accounts; C Admin creates them. Removal: yes / no. | B | Before week 2 |
| OI-19 | Locked accounts: are active sessions ended at once? Are existing holds cancelled? Can an Admin unlock? How does the Admin find accounts (list, search by email)? | Sessions: A end at once; B end at token expiry. Holds: A cancel; B keep. Unlock: yes / no. | B | Before week 5 |
| OI-20 | What makes a ticket `VOID`? | A: Admin action. B: refund (Later). C: remove `VOID` from the MVP. | B | Before week 4 |
| OI-21 | How does the Admin find `NEEDS_REFUND` orders to handle them outside the system? | A: list in the Admin area. B: database query; documented in the README. | A + B | Before week 3 |
| OI-22 | Buyer list CSV columns, and how long personal data is kept. | Columns: email, ticket type, quantity, order time, …. Retention: a period, or "until the demo is reset". | B | Before week 6 |
| OI-23 | Sales dashboard: maximum update delay (NFR-USE-02), whether held counts are shown, and whether revenue counts only `PAID` orders. | Delay: a number in seconds. Revenue: A `PAID` only; B `PAID` plus `NEEDS_REFUND`. | B | Before week 6 |
| OI-24 | The overview says the Scheduler "handles stuck orders". Which orders count as stuck beyond those SF-03 expires (for example `PAID` orders whose `OrderPaid` message reached the dead-letter queue)? | A: none; SF-03 is enough. B: add a function that reports or reprocesses them. | A | Before week 3 |
| OI-25 | The overview lists a per-device/IP ticket limit; the plan has only a per-account limit and per-IP rate limits. Is a per-device or per-IP ticket limit required? | A: no; per-account only. B: per-IP ticket limit. | A | Before week 5 |
| OI-26 | Password policy and session lifetimes (access token, refresh token). | Minimum length and rules; lifetimes in minutes and days. | B | Week 1 |
| OI-27 | What does the system health page show? | A: up/down per instance and per dependency (database, cache, broker, Email Service). B: the raw health endpoint output. | B | Before week 6 |
| OI-28 | A Buyer resends `POST /api/orders` with the same idempotency key but a different selection. | A: return the existing order. B: reject with an error. | A | Before week 3 |
| OI-30 | If tickets were issued on an earlier attempt but the email failed, does a redelivered `OrderPaid` resend the email? | A: yes; email sending is tracked separately from ticket issuing. B: no; the Buyer sees tickets in "My tickets". | B | Before week 4 |
| OI-31 | Which SMTP provider does the online demo use? | A free-tier provider to choose. | B | Before week 7 |
