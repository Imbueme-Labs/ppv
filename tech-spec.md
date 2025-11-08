# Pay-Per-View (PPV) Streaming Platform — Technical Specification

## 1. Overview & Goals

The Pay-Per-View (PPV) Streaming Platform provides a secure, branded environment for a single creator to host live and on-demand events using Mux as the streaming backbone.
The system enables users to:
	•	Purchase access to specific live or recorded events
	•	Receive time-bound tokens for playback authorization
	•	View content seamlessly across devices via adaptive streaming

Primary Objectives
	•	Deliver a frictionless viewer experience from payment to playback
	•	Provide secure and scalable streaming using Mux’s APIs
	•	Offer robust analytics for quality of experience (QoE) and revenue tracking
	•	Maintain consistent branding for a single creator ecosystem


## 2. System Architecture Summary

### Core Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js (React), TailwindCSS |
| Backend | Node.js (Express or Fastify), TypeScript |
| Streaming Core | Mux (Live Streams, VOD Assets, Playback IDs) |
| Payments | Stripe Checkout + Webhooks |
| Database | PostgreSQL/MongoDB + Redis (for token caching) |
| CDN | Cloudflare or AWS CloudFront |
| Hosting | Vercel (Frontend), AWS ECS or Lambda (Backend) |


## 3. Core Components

### 3.1 Frontend (Viewer Portal)
	•	Next.js-based single-creator site with branded theming
	•	Public pages: Upcoming Events, Past Events, Login/Register, and Purchase
	•	Authenticated pages: Watch Event, My Library, Account Settings
	•	Integrates Stripe Checkout for purchases and Mux Player SDK for playback
	•	Client retrieves playback tokens via secure backend calls

### 3.2 Backend API Gateway

Acts as the central orchestration layer between user actions, Mux APIs, and payment logic.

#### Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/events/:id/purchase` | Initiate a Stripe Checkout session |
| GET | `/api/events/:id/status` | Verify purchase/access rights |
| GET | `/api/playback/:id/token` | Generate signed playback token from Mux |
| POST | `/api/webhooks/mux` | Handle Mux event updates |
| POST | `/api/webhooks/stripe` | Handle payment confirmations |


### 3.3 Payment & Access Control
	•	Stripe Checkout handles payment processing and confirmation
	•	On payment success, backend issues a time-limited access token bound to user and event
	•	Tokens cached in Redis for fast retrieval
	•	Expiration logic managed via cron or Redis TTL
	•	Supports single purchase and limited-time access (e.g., 48 hours)


### 3.4 Mux Integration (Live & VOD)

#### Live Streams
	•	Created via POST /video/v1/live-streams
	•	stream_key and playback_id stored in database
	•	Auto-archived to VOD on stream completion

#### VOD Assets
	•	Uploaded assets or recorded live streams reference asset_id and playback_id
	•	Signed playback URLs issued to clients

#### Playback Flow
	1.	User purchases event
	2.	Stripe webhook confirms payment → backend generates access token
	3.	Frontend requests playback URL → backend requests signed URL from Mux
	4.	Backend returns playback_id and signed URL
	5.	Frontend plays video via Mux Player

### 3.5 Authentication & Authorization
	•	Firebase/Clerk Auth for user identity management
	•	Backend validates Firebase/Clerk JWT for each request
	•	RBAC (Role-Based Access Control):
	•	Viewer: Purchase and watch events
	•	Admin: Manage events and content uploads

### 3.6 Database Schema Overview

| Table | Key Fields | Description |
|-------|------------|-------------|
| `users` | `id, email, role, created_at` | Viewer accounts |
| `events` | `id, title, mux_asset_id, mux_playback_id, price` | Event metadata |
| `purchases` | `id, user_id, event_id, status, expires_at` | Purchase history |
| `mux_events` | `id, mux_event_type, data` | Mux webhook logs |
| `analytics` | `id, user_id, event_id, watch_time, qoe_score` | Quality of experience and viewing metrics |

### 3.7 CDN / Asset Delivery
	•	Cloudflare or AWS CloudFront caches static assets (HTML, JS, CSS)
	•	Mux CDN distributes video streams globally using adaptive bitrate streaming
	•	Playback URLs are signed to enforce access control

### 3.8 Analytics & QoE Metrics
	•	Track QoE metrics: startup latency, buffering ratio, bitrate switches, and watch duration
	•	Collect Mux telemetry via webhooks and frontend analytics SDK
	•	Aggregate results into a reporting dashboard for admins

## 4. Data Flow (Purchase → Playback)

```mermaid
sequenceDiagram
  participant U as User
  participant FE as Frontend
  participant BE as Backend API
  participant S as Stripe
  participant M as Mux
  participant DB as Database

  U->>FE: Clicks "Buy Event"
  FE->>BE: POST /events/:id/purchase
  BE->>S: Create Checkout Session
  S-->>FE: Redirect to Stripe Checkout
  U->>S: Completes Payment
  S-->>BE: Payment Success Webhook
  BE->>DB: Record purchase, generate access token
  U->>FE: Navigates to Watch Page
  FE->>BE: GET /playback/:id/token
  BE->>M: Request signed playback URL
  M-->>BE: Return signed URL
  BE-->>FE: Return playback_id + URL
  FE->>U: Stream video using Mux Player
```

## 5. Scalability & Reliability
	•	Horizontal scaling for API layer using AWS ECS or Lambda
	•	Mux auto-scales live streaming and VOD delivery
	•	Edge caching via CDN minimizes backend load
	•	Webhook queues (e.g., SQS, RabbitMQ) ensure reliable async processing
	•	Database replication supports read scalability and disaster recovery


## 6. Security & Compliance
	•	HTTPS enforced on all endpoints
	•	JWT tokens with short TTL for API calls
	•	Signed Mux playback URLs prevent unauthorized access
	•	Stripe PCI compliance ensures secure payment flow
	•	Audit logging for admin and webhook actions
	•	Cloudflare WAF + rate limiting for abuse prevention


## 7. Monitoring, Alerting & Observability
	•	Mux Webhooks for lifecycle events (stream start, idle, asset ready)
	•	Stripe Webhooks for payment confirmation
	•	CloudWatch / Datadog for API metrics and logs
	•	Alerting for failed streams, webhook retries, and token generation errors
	•	QoE dashboard visualizes Mux performance metrics and viewer behavior

## 8. Future Enhancements

| Feature | Description |
|---------|-------------|
| Subscriptions | Introduce recurring access passes |
| In-app Chat | Enable real-time viewer interaction during streams |
| Manual Bitrate Control | Let users select streaming quality |
| Clips / Highlights | Create and share short event clips |
| AI QoE Analyzer | Automatically correlate QoE data with churn and revenue |
