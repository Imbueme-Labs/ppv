```mermaid
graph TB
  subgraph Client
    U[Web / iOS / Android / TV Apps]
  end

  subgraph Edge
    CDN[CDN & Edge Cache]
    WAF[WAF / Bot & DDoS Protection]
  end

  subgraph Platform
    APIGW[API Gateway & AuthZ]
    IDP["Auth (OIDC: email/SSO/Apple/Google)"]
    SVC_USERS[User Service]
    SVC_CATALOG["Catalog Service<br/>(Events, VOD, SKUs, windows)"]
    SVC_CHECKOUT[Checkout Service]
    SVC_ENT[Entitlement Service]
    SVC_PLAY["Playback Service<br/>(Mux token minting)"]
    SVC_NOTIF[Notifications]
    SVC_ADMIN[Admin / CMS]
    MQ[Event Bus / Queue]
    CACHE[(Redis / KeyDB)]
    PG[(OLTP DB: Postgres)]
    OBJ[(Object Storage: S3/GCS)]
    LOGS[Logs / Metrics / Traces]
    FS[Feature Flags]
  end

  subgraph External
    MUX["Mux Video<br/>(Live, VOD, Assets, Playback IDs, DRM)"]
    STRIPE["Stripe<br/>(Payments, Webhooks)"]
    EMAIL["Email/SMS Push"]
  end

  %% Client requests (solid arrows)
  U -->|"Request"| CDN -->|"Request"| WAF -->|"Request"| APIGW
  
  %% API Gateway to services (requests)
  APIGW -->|Request| IDP
  APIGW -->|Request| SVC_CATALOG -->|Query| PG
  APIGW -->|Request| SVC_CHECKOUT -->|API Call| STRIPE
  APIGW -->|Request| SVC_ENT -->|Query| PG
  APIGW -->|Request| SVC_PLAY -->|API Call| MUX
  SVC_PLAY -->|Read/Write| CACHE
  APIGW -->|Request| SVC_USERS -->|Query| PG
  APIGW -->|Request| SVC_NOTIF -->|Send| EMAIL
  APIGW -->|Log| LOGS
  
  %% Responses (dashed arrows)
  APIGW -.->|Response| WAF -.->|Response| CDN -.->|Response| U
  IDP -.->|Token| APIGW
  SVC_CATALOG -.->|Data| APIGW
  PG -.->|Data| SVC_CATALOG
  SVC_CHECKOUT -.->|Status| APIGW
  STRIPE -.->|Result| SVC_CHECKOUT
  SVC_ENT -.->|Entitlement| APIGW
  PG -.->|Data| SVC_ENT
  SVC_PLAY -.->|Token| APIGW
  MUX -.->|Token/Data| SVC_PLAY
  SVC_USERS -.->|User Data| APIGW
  PG -.->|Data| SVC_USERS
  
  %% Webhooks (dotted arrows with labels)
  STRIPE -.->|Webhook| APIGW
  MUX -.->|Webhook| APIGW
  
  %% Admin operations (solid for requests)
  SVC_ADMIN -->|Manage| SVC_CATALOG
  SVC_ADMIN -->|Configure| MUX
  SVC_ADMIN -->|Upload| OBJ
  
  %% Async/Queue (dotted)
  MQ -.->|Event| SVC_NOTIF
  
  %% Media delivery (dotted, already indicates response flow)
  MUX -.->|HLS/DASH with DRM| CDN -.->|Stream| U
```