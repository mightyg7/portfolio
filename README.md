# Mehrag Faiz

Full-stack systems I've built for fashion e-commerce.

---

## Mehrag Intel

**Competitor intelligence platform that discovers and monitors fashion dropshippers via Meta Ad Library.**

### What It Does

- Discovers fashion stores advertising on Meta using AI-powered classification (Claude) and smart keyword selection (Thompson Sampling)
- Monitors daily ad counts, detects trends, and auto-classifies store health/status
- Tracks Shopify collections for product launches and generates AI-driven insights on competitor strategy
- Runs fully automated nightly pipelines (discovery → monitoring → insights → morning briefing)

### Tech Stack

Python / FastAPI / SQLAlchemy / PostgreSQL · React 19 / TypeScript / TanStack Query / Tailwind CSS / Recharts · Anthropic Claude (Haiku + Sonnet) for classification & analysis · Apify for Meta Ad Library scraping · APScheduler for nightly automation · Deployed on Render

### Architecture

```mermaid
graph TB
    subgraph Frontend
        UI[React SPA<br/>TypeScript · TanStack Query · Recharts]
    end

    subgraph Backend
        API[FastAPI Server]
        Scheduler[APScheduler]
    end

    subgraph Database
        DB[(PostgreSQL)]
    end

    subgraph External APIs
        Apify[Apify<br/>Ad Scraping]
        Claude[Claude AI<br/>Classification · Insights]
        Shopify[Shopify<br/>Collections Tracking]
    end

    subgraph Scheduled Jobs
        J1[Discovery — 4:00 AM]
        J2[Monitoring — 5:00 AM]
        J3[Insights — 6:00 AM]
        J4[Briefing — 6:30 AM]
    end

    UI <-->|REST API| API
    API <--> DB
    API --> Apify
    API --> Claude
    API --> Shopify
    Scheduler --> J1
    Scheduler --> J2
    Scheduler --> J3
    Scheduler --> J4
```

### Discovery Pipeline

```mermaid
flowchart LR
    A[Keyword Selection<br/>Thompson Bandit] --> B[Apify Scrape<br/>200 ads]
    B --> C[Extract Store URLs]
    C --> D[Blacklist Filter]
    D --> E[Shopify Verify<br/>meta.json]
    E --> F[Ad Count Check<br/>30+ threshold]
    F --> G[AI Fashion Detection<br/>domain → text → vision]
    G --> H[Classify<br/>TRACKED · WATCHLIST · REJECTED]
    H --> I[Save + Track Collections]
```

**Status:** Active development

---

## Garment Swap

**End-to-end e-commerce ops platform for fashion brands — from product sourcing to ad automation.**

### What It Does

- Scrapes and imports products with AI-enhanced copywriting (Claude) and virtual try-on image generation (FASHN API)
- Automates Meta Ads campaign creation and runs an auto-kill engine that pauses underperforming campaigns in real-time
- Tracks profitability per product with COGS, ad spend, ROAS, and refund calculations
- Monitors quality control with automated alerts when sales velocity or revenue thresholds are hit

### Tech Stack

Node.js / Express / SQLite · Vanilla HTML/CSS/JS + React (Meta Ads dashboard) · Shopify REST & GraphQL APIs · Meta Graph API for campaign management · Anthropic Claude for AI copywriting · FASHN API for virtual try-on · Google Drive/Sheets integration · Deployed on Render

### Architecture

```mermaid
graph TB
    subgraph Frontend
        Pages[HTML/JS Pages]
        React[React SPA<br/>Meta Ads Dashboard]
    end

    subgraph Backend
        Server[Express Server]
        QC[QC Sync<br/>every 60 min]
        AK[Auto-Kill Engine<br/>every 5 min]
    end

    subgraph Database
        DB[(SQLite)]
    end

    subgraph External APIs
        Shopify[Shopify<br/>Products · Orders]
        Meta[Meta Graph API<br/>Campaigns]
        FASHN[FASHN<br/>Virtual Try-On]
        Claude[Claude<br/>AI Copywriting]
        Google[Google<br/>Drive · Sheets]
    end

    Pages <-->|REST API| Server
    React <-->|REST API| Server
    Server <--> DB
    Server --> Shopify
    Server --> Meta
    Server --> FASHN
    Server --> Claude
    Server --> Google
    QC --> Server
    AK --> Server
```

### Product Lifecycle

```mermaid
flowchart LR
    A[Scrape Product] --> B[AI Enhancement<br/>Claude]
    B --> C[Virtual Try-On<br/>FASHN]
    C --> D[Image Management]
    D --> E[Import to Shopify]
    E --> F[Create Meta Campaign]
    F --> G[Auto-Kill Monitoring]
    G --> H[QC Tracking]
    H --> I[Profitability Analysis]
```

**Status:** In use (production)
