# Features

This document describes the user-facing capabilities of 313 Connect.

## Current Version: v0.2 — Lead Generation Platform

**"I Got a Guy for That"** — Transform your network into a lead generation machine.

## Feature Overview

| Feature | Status | Description |
|---------|--------|-------------|
| Identity System | ✅ Shipped | Claim unique 313 numbers, DPoP authentication |
| Offerings | ✅ Shipped | Create and manage services/products |
| Shareable Cards | ✅ Shipped | Generate trackable URLs and QR codes |
| Analytics | ✅ Shipped | Track views, shares, and conversions |
| Marketplace | ✅ Shipped | Location-based discovery at events |
| Referrals | ✅ Shipped | Track network effect and connections |
| P2P Messaging | 🔜 Planned | Direct encrypted communication |
| Mobile App | 🔜 Planned | React Native companion |

## Authentication & Identity

### DPoP Authentication
- Wallet-based authentication using Ed25519 keypairs
- QR code challenge generation for secure login
- JWT token issuance with automatic refresh
- Protected routes with server-side validation

### 313 Number System
- Claim unique 3-6 digit numbers (e.g., "313562")
- Real-time availability checking
- Decentralized identifier (DID) tied to each number

## Offerings Management

Create and manage services, products, or skills you want to promote.

**Capabilities:**
- Add title, description, category, and pricing
- Include contact methods (email, phone)
- Toggle active/inactive status
- 11+ categories: Art, Tech, Music, Tattoos, Food, Fashion, and more

**Routes:**
- `/offerings/create` — Create new offering
- `/offerings` — View and manage all offerings

## Shareable Cards

Generate trackable cards for your offerings.

**Features:**
- Unique shareable URLs for each offering
- QR code generation for in-person sharing
- Share via Twitter, email, or direct link
- Public card view (no auth required)
- Automatic view and conversion tracking

**Routes:**
- `/cards/[shareUrl]` — Public card view

## Analytics Dashboard

Track your performance across all cards and offerings.

**Metrics:**
- Total cards created
- Total views across all cards
- Share count and conversion count
- Conversion rate percentage
- Top performing cards
- Recent views timeline
- Source tracking (where views originate)

**Route:** `/analytics`

## Location-Based Marketplace

Discover and be discovered at events and locations.

**Go Live Feature:**
- Toggle location sharing on/off
- Select which offering to promote
- Auto-expire after 4 hours
- Privacy controls (all, connections only, invisible)

**Discovery:**
- See users within 25 miles
- Real-time location updates (30-second intervals)
- Filter by distance
- View offerings and contact info

**Route:** `/marketplace`

## Referral Network

Build reputation as "the person who knows a guy."

**Tracking:**
- Automatic referral link creation from card shares
- Track when people connect through your cards
- See conversion status (pending/completed)

**Dashboard:**
- Total referrals made
- Completion rates
- Referral history
- Network growth metrics

**Route:** `/referrals`

## API Endpoints

### Offerings
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/offerings` | Create offering |
| GET | `/api/offerings` | List user's offerings |
| PATCH | `/api/offerings/[id]` | Update offering |
| DELETE | `/api/offerings/[id]` | Delete offering |

### Cards
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/cards` | Create card |
| GET | `/api/cards/[shareUrl]` | Get card details (public) |
| POST | `/api/cards/[shareUrl]/view` | Track view |
| POST | `/api/cards/[shareUrl]/convert` | Track conversion |

### Analytics
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/analytics/overview` | Get all stats |

### Marketplace
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/marketplace/go-live` | Go live |
| DELETE | `/api/marketplace/go-live` | Stop live |
| GET | `/api/marketplace/go-live` | Check live status |
| GET | `/api/marketplace/nearby` | Get nearby users |

### Referrals
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/referrals` | Get user's referrals |

## Roadmap

### v0.3 — P2P Communication
- Encrypted peer-to-peer messaging
- Nostr protocol integration

### v0.4 — Node Verification
- Wi-Fi and geolocation presence verification
- Community hub integration

### v0.5 — Community Hubs
- Node registry and dashboards
- Regional admin tools

### v1.0 — Full Network Launch
- 3,000+ verified Detroit users
- Mobile app release
- On-chain DID anchoring

For detailed feature specifications, see [FEATURES.md](../FEATURES.md) and [docs/PRD.md](../docs/PRD.md).
