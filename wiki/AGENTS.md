# AGENTS

Guidelines for contributors and cloud agents working on 313 Connect.

## Purpose

This document establishes rules for maintaining documentation alongside code changes. When meaningful changes land, the wiki should reflect them.

## Core Principles

1. **Documentation follows code** — After shipping features, update relevant wiki pages
2. **Keep it current** — Stale docs are worse than no docs
3. **Link, don't duplicate** — Reference existing docs rather than copying content
4. **Honest stubs are okay** — Placeholder sections are better than outdated information

## After Meaningful PRs

When a PR makes meaningful changes, update the wiki:

### Feature Changes → Update `wiki/features.md`
- New user-facing capabilities
- API endpoint additions or changes
- Feature status changes (planned → shipped)

### Architecture Changes → Update `wiki/architecture.md`
- New components or services
- Database schema changes
- Tech stack additions
- Deployment changes

### Tooling Changes → Update `wiki/tools.md`
- New development commands
- Build process changes
- New dependencies or dev tools
- Deployment hook changes

### Wiki Structure → Update `wiki/README.md`
- New wiki pages
- Changed page names
- Updated quick links

## What Counts as "Meaningful"

**Update wiki for:**
- New features or endpoints
- Breaking changes
- Architecture decisions
- New dependencies
- Deployment changes

**Skip wiki updates for:**
- Bug fixes (unless they reveal documentation errors)
- Refactors without external impact
- Test additions
- Code style changes

## Commit Guidelines

When updating wiki docs:

```bash
# Standalone doc update
git commit -m "docs: update features.md with analytics API"

# With feature work
git commit -m "feat: add conversion tracking

- Track contact clicks on cards
- Update wiki/features.md"
```

## For Cloud Agents

When working as a cloud agent:

1. **Check wiki first** — Read relevant wiki pages before making changes
2. **Update as you go** — Don't defer wiki updates to later PRs
3. **Preserve structure** — Match existing formatting and tone
4. **Honest stubs** — Mark incomplete sections clearly
5. **Root README link** — Ensure `README.md` links to `wiki/README.md`

### Example Workflow

```
1. Read wiki/architecture.md to understand current state
2. Make code changes
3. Update wiki/features.md if adding user-facing capability
4. Update wiki/architecture.md if changing system design
5. Verify root README still links to wiki
6. Commit with descriptive message
```

## Wiki Structure

```
wiki/
├── README.md        # Index with links to all pages
├── architecture.md  # System design and tech stack
├── features.md      # User-facing capabilities
├── tools.md         # Development and deployment tools
└── AGENTS.md        # This file
```

## Cross-References

Related documentation outside the wiki:

| Document | Location | Purpose |
|----------|----------|---------|
| PRD | `docs/PRD.md` | Product requirements and vision |
| PAD | `docs/PAD.md` | Detailed architecture decisions |
| Setup | `SETUP.md` | Development environment setup |
| Deployment | `DEPLOYMENT.md` | Production deployment guide |
| Features | `FEATURES.md` | Detailed feature documentation |

## Questions

If documentation seems wrong or unclear:
1. Open an issue describing the discrepancy
2. Fix it in the same PR if confident
3. Mark with `<!-- TODO: verify -->` if unsure

---

*This file follows the Drifter stack documentation conventions.*
