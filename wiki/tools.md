# Tools

This document describes the development tools, deployment hooks, and automation used in 313 Connect.

## Development Tools

### Package Management

| Tool | Usage |
|------|-------|
| Yarn | Primary package manager (`yarn install`, `yarn add`) |
| Node.js 18+ | Runtime requirement |

### Build & Dev

| Command | Description |
|---------|-------------|
| `yarn dev` | Start development server with Turbopack |
| `yarn build` | Production build |
| `yarn start` | Start production server |
| `yarn lint` | Run ESLint |

### Database Tools

| Tool | Command | Description |
|------|---------|-------------|
| Drizzle Kit | `yarn db:generate` | Generate migration files |
| Drizzle Kit | `yarn db:push` | Push schema to database |
| Drizzle Kit | `yarn db:studio` | Open Drizzle Studio GUI |
| Seed Script | `yarn db:seed` | Seed database with sample data |

### Turso CLI

```bash
# Install Turso CLI
curl -sSfL https://get.tur.so/install.sh | bash

# Create database
turso db create 313connect

# Get connection URL
turso db show 313connect --url

# Generate auth token
turso db tokens create 313connect
```

## Code Quality

### ESLint

Configuration: `eslint.config.mjs`

Extends:
- `eslint-config-next` (Next.js recommended rules)

### TypeScript

Configuration: `tsconfig.json`

- Strict mode enabled
- Path aliases configured

## Deployment

### Vercel

313 Connect deploys automatically to Vercel:

- **Trigger**: Push to `main` branch
- **Build**: `next build`
- **Framework**: Next.js (auto-detected)
- **Edge Functions**: API routes run on Vercel Edge

### Environment Variables

Required environment variables (set in Vercel dashboard or `.env.local`):

| Variable | Description |
|----------|-------------|
| `TURSO_DATABASE_URL` | Turso database connection URL |
| `TURSO_AUTH_TOKEN` | Turso authentication token |
| `JWT_SECRET` | Secret for signing JWT tokens |
| `NEXT_PUBLIC_APP_URL` | Public application URL |

### Deploy Hooks

Vercel provides deploy hooks for CI/CD integration:

1. Go to Project Settings → Git → Deploy Hooks
2. Create a hook for your environment
3. Trigger via HTTP POST to the hook URL

## Automation

### Git Workflow

Standard branch naming:
- `feature/*` — New features
- `fix/*` — Bug fixes
- `docs/*` — Documentation only
- `agentic/*` — Cloud agent work

### Database Migrations

When changing the schema:

1. Edit `src/db/schema.ts`
2. Run `yarn db:generate` to create migration
3. Run `yarn db:push` to apply changes
4. Test locally before deploying

### Seed Data

The seed script (`src/db/seed.ts`) populates:
- Sample users and identities
- Demo offerings across categories
- Test events and regions

Run with `yarn db:seed` after schema changes.

## Monitoring

### Vercel Analytics

- Web Vitals (LCP, FID, CLS)
- API response times
- Error tracking

### Logs

Access via Vercel Dashboard:
- Function logs for API routes
- Build logs for deployments
- Runtime errors

## Future Tools

### Planned Additions

| Tool | Purpose |
|------|---------|
| Prettier | Code formatting |
| Jest | Unit testing |
| Playwright | E2E testing |
| Sentry | Error tracking |

### MCP Integration

Model Context Protocol tools may be added for:
- Database queries via natural language
- Deployment status checks
- Analytics queries

For deployment details, see [DEPLOYMENT.md](../DEPLOYMENT.md).
