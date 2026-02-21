# AGENTS.md

Guidelines for AI agents working in this repository.

## Repository Overview

This repository contains **Agent Skills** for AI agents following the [Agent Skills specification](https://agentskills.io/specification.md). It also serves as a **Claude Code plugin marketplace** via `.claude-plugin/marketplace.json`.

- **Name**: Marketing Skills for Impulze.ai
- **GitHub**: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- **Creator**: Corey Haines
- **License**: MIT

## Before Starting Any Marketing Task

Always read `.claude/product-marketing-context.md` before writing skills, ads, copy, or content. It contains segment strategy, ICP, personas, and positioning that should inform all output.

---

## Platform Context: Impulze.ai

You are working on marketing skills for **Impulze.ai**, an influencer marketing platform. When writing or improving skills, ground them in the platform's real capabilities.

### What Impulze.ai Does

Impulze.ai is an end-to-end influencer marketing platform for brands and agencies. Core capabilities:

- **Discovery**: Search 400M+ creators on Instagram, TikTok, and YouTube using 30+ filters (location, engagement quality, audience demographics, past brand collaborations, etc.)
- **Analysis**: Instant influencer reports — engagement rates, credibility scores, audience details, brand affinities, sponsored content history, similar creators
- **Outreach**: Bulk outreach with personalized templates and automated follow-ups
- **CRM**: Store creator profiles, briefs, contracts, content, codes, and payments in one workspace
- **Campaign Management**: Track content delivery, campaign performance, and ROI from one dashboard
- **Reporting**: One-click whitelabel reports for client-facing work
- **SocialiQ**: Chrome extension to qualify creators directly on social media

### Pricing Plans

| Plan | Price | Best For |
|------|-------|----------|
| Free | $0/mo | Exploring creator discovery (limited credits) |
| Starter | $49/mo (or $89/mo monthly) | Finding and evaluating creators; basic CRM |
| Professional | $199/mo | Running full campaigns; outreach automation; team of up to 5; whitelabel reports |
| Enterprise | Custom | Large-scale programs; custom API; dedicated success manager; data migration |

**Key credit limits (Starter / Professional):**
- Search page credits: 150 / 1,000
- Contact unlocks: 150 / 1,000
- Profile analytics reports: 30 / 100
- Influencer outreach: — / 200
- Active campaigns: — / 100

### Primary Users

- **Influencer marketing agencies** running programs for multiple clients
- **Consumer brands** building in-house influencer programs
- Teams currently juggling spreadsheets, multiple tools, and manual workflows

### Key Value Props

- 70% faster discovery vs manual research
- 30+ hours saved per week
- From 5–8 hours of manual discovery to 10–30 minutes
- From 4–6 hours of outreach to 5 minutes with bulk templates

---

## Repository Structure

```
marketingskills/
├── .claude-plugin/
│   └── marketplace.json   # Claude Code plugin marketplace manifest
├── skills/                # Agent Skills
│   └── skill-name/
│       └── SKILL.md       # Required skill file
├── tools/
│   ├── clis/              # Zero-dependency Node.js CLI tools
│   ├── integrations/      # API integration guides per tool
│   └── REGISTRY.md        # Tool index with capabilities
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Build / Lint / Test Commands

**Skills** are content-only (no build step). Verify manually:
- YAML frontmatter is valid
- `name` field matches directory name exactly
- `name` is 1-64 chars, lowercase alphanumeric and hyphens only
- `description` is 1-1024 characters

**CLI tools** (`tools/clis/*.js`) are zero-dependency Node.js scripts (Node 18+). Verify with:
```bash
node --check tools/clis/<name>.js   # Syntax check
node tools/clis/<name>.js           # Show usage (no args = help)
node tools/clis/<name>.js <cmd> --dry-run  # Preview request without sending
```

## Agent Skills Specification

Skills follow the [Agent Skills spec](https://agentskills.io/specification.md).

### Required Frontmatter

```yaml
---
name: skill-name
description: What this skill does and when to use it. Include trigger phrases.
---
```

### Frontmatter Field Constraints

| Field         | Required | Constraints                                                      |
|---------------|----------|------------------------------------------------------------------|
| `name`        | Yes      | 1-64 chars, lowercase `a-z`, numbers, hyphens. Must match dir.   |
| `description` | Yes      | 1-1024 chars. Describe what it does and when to use it.          |
| `license`     | No       | License name (default: MIT)                                      |
| `metadata`    | No       | Key-value pairs (author, version, etc.)                          |

### Name Field Rules

- Lowercase letters, numbers, and hyphens only
- Cannot start or end with hyphen
- No consecutive hyphens (`--`)
- Must match parent directory name exactly

**Valid**: `page-cro`, `email-sequence`, `ab-test-setup`
**Invalid**: `Page-CRO`, `-page`, `page--cro`

### Optional Skill Directories

```
skills/skill-name/
├── SKILL.md        # Required - main instructions (<500 lines)
├── references/     # Optional - detailed docs loaded on demand
├── scripts/        # Optional - executable code
└── assets/         # Optional - templates, data files
```

## Writing Style Guidelines

### Structure

- Keep `SKILL.md` under 500 lines (move details to `references/`)
- Use H2 (`##`) for main sections, H3 (`###`) for subsections
- Use bullet points and numbered lists liberally
- Short paragraphs (2-4 sentences max)

### Tone

- Direct and instructional
- Second person ("You are an influencer marketing expert helping an Impulze.ai user...")
- Professional but approachable

### Formatting

- Bold (`**text**`) for key terms
- Code blocks for examples and templates
- Tables for reference data
- No excessive emojis

### Clarity Principles

- Clarity over cleverness
- Specific over vague — reference Impulze.ai features by name when relevant
- Active voice over passive
- One idea per section

### Influencer Marketing Context

When writing skills relevant to influencer marketing, reference platform-specific workflows:
- **Discovery** → use Impulze.ai search with 30+ filters, similarity search, pre-built templates
- **Shortlisting** → save to Influencer Lists, use Credibility Score and engagement data
- **Outreach** → bulk email with personalized templates, automated follow-ups (Professional+)
- **CRM** → store briefs, contracts, content, codes, payments (all paid plans)
- **Campaigns** → track posts, deliverables, performance (Professional+)
- **Reporting** → whitelabel one-click reports for clients (Professional+)
- **SocialiQ** → Chrome extension for instant creator qualification on-platform

### Description Field Best Practices

The `description` is critical for skill discovery. Include:
1. What the skill does
2. When to use it (trigger phrases)
3. Related skills for scope boundaries

```yaml
description: When the user wants to find the right influencers for a campaign using Impulze.ai. Use when the user says "find influencers," "creator discovery," "shortlist creators," or "influencer search." For outreach workflows, see influencer-outreach.
```

## Claude Code Plugin

This repo also serves as a plugin marketplace. The manifest at `.claude-plugin/marketplace.json` lists all skills for installation via:

```bash
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills
```

See [Claude Code plugins documentation](https://code.claude.com/docs/en/plugins.md) for details.

## Git Workflow

### Branch Naming

- New skills: `feature/skill-name`
- Improvements: `fix/skill-name-description`
- Documentation: `docs/description`

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat: add skill-name skill`
- `fix: improve clarity in page-cro`
- `docs: update README`

### Pull Request Checklist

- [ ] `name` matches directory name exactly
- [ ] `name` follows naming rules (lowercase, hyphens, no `--`)
- [ ] `description` is 1-1024 chars with trigger phrases
- [ ] `SKILL.md` is under 500 lines
- [ ] No sensitive data or credentials

## Tool Integrations

This repository includes a tools registry for agent-compatible marketing tools.

- **Tool discovery**: Read `tools/REGISTRY.md` to see available tools and their capabilities
- **Integration details**: See `tools/integrations/{tool}.md` for API endpoints, auth, and common operations
- **MCP-enabled tools**: ga4, stripe, mailchimp, google-ads, resend, zapier

### Impulze.ai Native Integrations (Professional+ plans)

- **Zapier** — connect campaign data to other tools
- **Bitly** — link tracking for campaigns
- **Shopify** — coming soon

For custom API access and integration assistance, refer users to the Enterprise plan.

### Registry Structure

```
tools/
├── REGISTRY.md              # Index of all tools with capabilities
└── integrations/            # Detailed integration guides
    ├── ga4.md
    ├── stripe.md
    ├── rewardful.md
    └── ...
```

### When to Use Tools

Skills reference relevant tools for implementation. For example:
- `referral-program` skill → rewardful, tolt, dub-co, mention-me guides
- `analytics-tracking` skill → ga4, mixpanel, segment guides
- `email-sequence` skill → customer-io, mailchimp, resend guides
- `paid-ads` skill → google-ads, meta-ads, linkedin-ads guides

## Checking for Updates

When using any skill from this repository:

1. **Once per session**, on first skill use, check for updates:
   - Fetch `VERSIONS.md` from GitHub: https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/VERSIONS.md
   - Compare versions against local skill files

2. **Only prompt if meaningful**:
   - 2 or more skills have updates, OR
   - Any skill has a major version bump (e.g., 1.x to 2.x)

3. **Non-blocking notification** at end of response:
   ```
   ---
   Skills update available: X marketing skills have updates.
   Say "update skills" to update automatically, or run `git pull` in your marketingskills folder.
   ```

4. **If user says "update skills"**:
   - Run `git pull` in the marketingskills directory
   - Confirm what was updated

## Skill Categories

See `README.md` for the current list of skills organized by category. When adding new skills, follow the naming patterns of existing skills in that category.

### Influencer Marketing Skill Gaps to Fill

The following skill areas are relevant to Impulze.ai users and may not yet exist in this repo. Prioritise these when asked to create new skills:

- `influencer-discovery` — finding and filtering creators using platform search
- `influencer-outreach` — bulk outreach templates and follow-up sequences
- `influencer-brief` — writing creator briefs and campaign requirements
- `influencer-vetting` — evaluating creator fit using engagement, credibility, and audience data
- `campaign-reporting` — compiling and presenting influencer campaign results
- `ugc-strategy` — user-generated content campaigns and collection workflows
- `influencer-contract` — key terms and clauses for creator agreements
- `creator-relationship` — nurturing long-term creator partnerships
