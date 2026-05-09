# 313 Connect Wiki

**Your local network — verified by connection, rooted in Detroit.**

This wiki documents the architecture, features, and contributor guidelines for 313 Connect, a peer-to-peer local network that turns phone numbers into decentralized identifiers (DIDs) for Detroit residents.

## Quick Links

| Document | Description |
|----------|-------------|
| [Architecture](./architecture.md) | System design, tech stack, data flow, and component boundaries |
| [Features](./features.md) | User-facing capabilities, API endpoints, and feature roadmap |
| [Tools](./tools.md) | Development tools, deployment hooks, and automation |
| [AGENTS](./AGENTS.md) | Guidelines for contributors and cloud agents |

## Project Overview

313 Connect enables Detroit residents to:

- **Claim a 313 identity** — Choose a unique numeric ID tied to Detroit's area code
- **Verify through peers** — Build trust through mutual connections, not centralized auth
- **Share offerings** — "I Got a Guy for That" lead generation platform
- **Discover locally** — Location-based marketplace for events and pop-ups
- **Track referrals** — Build reputation as a community connector

## Tech Stack Summary

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 15, React 19, TypeScript, Styled Components |
| Database | Turso (SQLite), Drizzle ORM |
| Auth | DPoP (Demonstration of Proof-of-Possession), JWT |
| Identity | Wallet-based signatures, Ed25519 keypairs |
| Deployment | Vercel |

## Getting Started

For setup instructions, see the main [README](../README.md) or the [Setup Guide](../SETUP.md).

## Contributing

Before contributing, please read [AGENTS.md](./AGENTS.md) for guidelines on maintaining documentation and keeping the wiki up to date after meaningful changes.
