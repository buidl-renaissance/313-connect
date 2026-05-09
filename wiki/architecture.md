# Architecture

This document describes the system architecture for 313 Connect.

## Philosophy

313 Connect is built on a **local-first, progressive decentralization architecture**:

- **Community-rooted identity** — Numeric IDs tied to Detroit's 313 area code
- **Privacy by design** — User data stays local, peer verification over centralized auth
- **Real-world verification** — Physical presence and peer connections matter
- **Progressive enhancement** — Start simple, layer in complexity
- **Hyperlocal networking** — Regional communities and proximity-based discovery

## High-Level Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Client Layer                       │
│  ┌───────────────┐    ┌───────────────┐            │
│  │   Web (PWA)   │    │  Mobile (TBD) │            │
│  │   Next.js 15  │    │    Expo       │            │
│  └───────────────┘    └───────────────┘            │
└─────────────────────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────┐
│               Edge API Layer (Vercel)                │
│  ┌───────────────┐    ┌───────────────┐            │
│  │  API Routes   │    │  Middleware   │            │
│  │  (Serverless) │    │    (Auth)     │            │
│  └───────────────┘    └───────────────┘            │
└─────────────────────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────┐
│                    Data Layer                        │
│  ┌───────────────┐    ┌───────────────┐            │
│  │     Turso     │    │   Drizzle     │            │
│  │   (SQLite)    │    │     ORM       │            │
│  └───────────────┘    └───────────────┘            │
└─────────────────────────────────────────────────────┘
```

## Technology Stack

### Frontend

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Framework | Next.js 15 | React framework with SSR/SSG |
| Language | TypeScript | Type-safe development |
| Styling | Styled Components | CSS-in-JS with theming |
| State | React Hooks + Context | Local state management |

### Backend

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Runtime | Node.js 18+ | JavaScript runtime |
| API Routes | Next.js API Routes | Serverless API endpoints |
| Database | Turso | Distributed SQLite |
| ORM | Drizzle | Type-safe database queries |
| Auth | DPoP + JWT | Cryptographic identity |

## Database Schema

### Core Tables

| Table | Purpose |
|-------|---------|
| `users` | User accounts with wallet addresses |
| `identities` | Claimed 313 numbers |
| `profiles` | User profile information |
| `connections` | Peer-to-peer connections |
| `events` | Community events |
| `checkins` | Event attendance |

### Lead Generation Tables

| Table | Purpose |
|-------|---------|
| `offerings` | Services/products users offer |
| `cards` | Shareable trackable cards |
| `card_views` | View tracking with analytics |
| `card_shares` | Share event tracking |
| `conversions` | Conversion event tracking |
| `referrals` | Referral chain tracking |
| `live_locations` | Real-time marketplace positions |

### Auth Tables

| Table | Purpose |
|-------|---------|
| `auth_challenges` | Authentication challenges |
| `nonces` | Replay attack prevention |

## Directory Structure

```
313-connect/
├── src/
│   ├── pages/           # Next.js pages and API routes
│   │   ├── api/         # Serverless API endpoints
│   │   └── ...          # UI pages
│   ├── components/      # Reusable UI components
│   ├── context/         # React Context providers
│   ├── db/              # Database schema and utilities
│   ├── hooks/           # Custom React hooks
│   ├── styles/          # Global styles and themes
│   └── utils/           # Utility functions
├── docs/                # Product documentation
│   ├── PRD.md           # Product Requirements
│   └── PAD.md           # Architecture Details
├── wiki/                # Living documentation
└── public/              # Static assets
```

## Authentication Flow

The application uses DPoP (Demonstration of Proof-of-Possession) for authentication:

1. User generates Ed25519 keypair client-side
2. QR code challenge presented for verification
3. User signs challenge with private key
4. Server issues JWT token on successful verification
5. Protected routes validate JWT on each request

## Deployment

- **Hosting**: Vercel (automatic deployments from GitHub)
- **Database**: Turso (edge-distributed SQLite)
- **CDN**: Vercel Edge Network

## Future Architecture

The project roadmap includes:

- **Mobile app**: React Native (Expo) companion
- **P2P messaging**: Nostr protocol integration
- **BLE discovery**: Bluetooth proximity detection
- **Decentralized DID**: On-chain registry anchoring

For detailed architecture decisions and rationale, see [docs/PAD.md](../docs/PAD.md).
