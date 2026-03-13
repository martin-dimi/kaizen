# Kaizen (改善)

## The Philosophy
Kaizen is a Japanese practice of continuous improvement through small, deliberate daily changes.
But the word carries something deeper: the idea that excellence is never declared, only practiced.
You don't finish configuring your workflow — you refine it forever.

This project is named Kaizen because that's exactly what it does. Not a one-time audit. A living
system that watches how you work, finds the friction you've stopped noticing, and helps you build
the tools to remove it — permanently.

---

## The Vision
Think Jarvis and Tony Stark. Everything humming. Every tool where it should be. Every repeated
action already automated. Every gap already filled — often before you noticed it was a gap.

The workflow becomes invisible because it's perfect. You think, and things happen.

That's the end state. Kaizen is how you get there — not in one step, but through compounding daily
refinements. Each one small. The result, over time, transformative.

The analogy is Neovim: you learn the tool, then spend months tuning it — plugins, keybinds, LSPs —
until it feels like an extension of your hands. Your config becomes something others can use too.
Kaizen does this for your entire agentic coding workflow. And everything it discovers worth building
becomes an OSS project anyone can run.

---

## What Kaizen Is

A self-improving, model-agnostic, OSS meta-system with four responsibilities:

### 1. Observe
Integrate with Claude Code across every available surface — conversation logs, hooks (pre/post
tool use), CLAUDE.md, skills, MCP config — to build a rich picture of how you actually work.
Not just what you asked, but what fired, what got repeated, what was missing.

A lightweight CLI client (`kaizen`) runs on your local machine alongside Claude Code sessions,
shipping observations in real-time to the Kaizen server. The server can live anywhere: your
laptop, a home server, a VPS.

### 2. Reflect
Daily (or on-demand), run pattern analysis against accumulated observations. Apply a high bar:
only surface suggestions that feel like a no-brainer in hindsight. No minor tweaks. Only:
"why wasn't this already a thing?"

Analysis runs through the AI layer — model-agnostic by design. Today, one model. Eventually,
a council: multiple models deliberate on a suggestion, each bringing a different lens. The
result is a confidence-weighted insight, not a single model's opinion.

### 3. Spawn
For each approved suggestion, generate a full RFC for a new standalone OSS project — complete
with problem statement, proposed solution, stack, and success metrics specific to what that
project optimises for. On RFC approval: create a GitHub repo, scaffold the project, write the
initial code.

### 4. Monitor
Each spawned project defines its own success metrics in its RFC. Kaizen tracks those metrics
continuously and surfaces them in the dashboard. Did the new MCP reduce repeated tool calls?
Did the new skill shrink session length for that task type? The loop closes. The system learns.

---

## Core Data Model

```
Observation       → raw signal from the CLI client or MCP layer (log entry, hook event, etc.)
Pattern           → recurring signal detected across observations
Suggestion        → high-confidence insight derived from patterns (with approval workflow)
RFC               → structured proposal for a project born from a suggestion
Project           → spawned OSS repo, linked to its RFC and success metrics
Metric            → measurable outcome tracked per project over time
```

Every entity links back to its source. Every project links forward to its metrics.
Kaizen itself is one of these projects.

---

## Architecture: Server + CLI + MCP

```
┌──────────────────────────────────────────────────────────┐
│                       Your Laptop                        │
│                                                          │
│   Claude Code sessions                                   │
│   Hooks / logs / skills                                  │
│          │                                               │
│          ├── kaizen CLI ──────────────────────────────┐  │
│          │   (human interface: push, pull, approve)   │  │
│          │                                            │  │
│          └── kaizen MCP server ─────────────────────┐ │  │
│              (agent interface: query, create, spawn) │ │  │
│                                                      │ │  │
└──────────────────────────────────────────────────────┼─┼──┘
                                                       │ │
                                               HTTP/WS │ │
                                                       ▼ ▼
                              ┌──────────────────────────────────┐
                              │         Kaizen Server            │
                              │  (home server / VPS / local)     │
                              │                                  │
                              │  Observation ingestion           │
                              │  Pattern analysis (AI layer)     │
                              │  RFC generation                  │
                              │  GitHub integration              │
                              │  Metric monitoring               │
                              │  Web dashboard                   │
                              └──────────────────────────────────┘
```

### Two Interfaces, One Server

**CLI → human interface.** For when you're in the terminal and want to interact with Kaizen
without opening the dashboard. Push observations, pull suggestions, approve RFCs, trigger runs.

**MCP → agent interface.** Kaizen exposes itself as an MCP server. Claude Code connects to it
like any other MCP tool. Agents can then, from within any session:

- Query the pattern library ("what have I been repeating?")
- Pull pending suggestions mid-session
- Create a skill file from inside the session that just generated the need for it
- Approve an RFC without leaving the terminal
- Trigger a project spawn on the spot

This is the moment the loop fully closes: Kaizen observes a repeated multi-step pattern,
surfaces it as a suggestion, and an agent writes the skill, registers it, and it's live in
the next session. Zero human steps beyond the initial approval.

The MCP surface starts minimal and grows. The architecture supports it from day one.

---

## The Suggestion Bar

Suggestions must clear a high bar before surfacing. The analysis prompt explicitly filters for:

- **Frequency**: occurred across multiple sessions, not once
- **Effort delta**: the fix saves meaningful time or cognitive load
- **Obviousness**: in hindsight, it should feel like "of course"
- **Buildability**: concrete enough that a project or config change can address it

If a suggestion doesn't pass all four — it doesn't surface.

---

## The Model Council (future)

The AI layer is model-agnostic from day one (Vercel AI SDK). The immediate benefit is
flexibility — swap models, tune costs, test quality. The longer-term design is a council:
multiple models independently analyse the same pattern set and produce suggestions. Kaizen
aggregates them — surfacing only suggestions where models converge, flagging divergence as
signal. No single model's blind spots define your workflow.

---

## Project Lifecycle

```
Pattern detected
      ↓
Suggestion surfaced (dashboard + CLI + MCP)
      ↓
User or agent approves suggestion
      ↓
Kaizen generates RFC (problem, solution, stack, success metrics)
      ↓
User reviews + approves RFC
      ↓
GitHub repo created → scaffolded → code written
      ↓
User incorporates project into workflow
      ↓
Kaizen monitors success metrics → surfaces further improvements
      ↓
Project evolves. Or gets deprecated. Both are valid signals.
```

---

## Stack

| Concern | Choice | Why |
|---|---|---|
| Runtime | Bun | Fast, TypeScript-native, great DX |
| Language | TypeScript | Shared types across all packages |
| API server | Hono | Lightweight, Bun-native |
| Frontend | React + Tailwind | Simple, no magic |
| Database | PostgreSQL + Drizzle ORM | Type-safe, production-grade |
| AI layer | Vercel AI SDK (`ai`) | Model-agnostic, council-ready |
| MCP | `@modelcontextprotocol/sdk` | Official MCP SDK |
| GitHub | Octokit | Repo creation + management |
| CLI | Commander.js | Arg parsing for the CLI client |
| Scheduling | Bun-native cron / `node-cron` | Daily analysis runs |
| Public access | Cloudflare Tunnel (`cloudflared`) | Home server → public URL |
| Package manager | Bun workspaces | Monorepo management |

---

## Project Structure

```
kaizen/
├── apps/
│   ├── server/                   # Kaizen server
│   │   └── src/
│   │       ├── observe/          # Observation ingestion + Claude Code integration
│   │       ├── analyze/          # Pattern detection, suggestion scoring, AI layer
│   │       ├── rfc/              # RFC generation + approval workflow
│   │       ├── spawn/            # GitHub repo creation, project scaffolding
│   │       ├── monitor/          # Metric tracking per spawned project
│   │       ├── db/               # Drizzle schema + migrations (PostgreSQL)
│   │       └── dashboard/        # Hono API + React + Tailwind frontend
│   │
│   ├── cli/                      # Human-facing terminal interface
│   │   └── src/
│   │       ├── hooks/            # Claude Code hook handlers
│   │       ├── push/             # Ship observations to server
│   │       └── pull/             # Display suggestions, approve/dismiss in terminal
│   │
│   └── mcp/                      # Agent-facing MCP server
│       └── src/
│           ├── tools/            # MCP tool definitions
│           │   ├── patterns.ts   # Query pattern library
│           │   ├── suggestions.ts # Pull + approve suggestions
│           │   ├── skills.ts     # Create/register skill files
│           │   ├── rfcs.ts       # Generate + approve RFCs
│           │   └── spawn.ts      # Trigger project spawning
│           └── server.ts         # MCP server entry point
│
├── packages/
│   └── shared/                   # Shared types: Observation, Pattern, Suggestion, RFC, etc.
│
├── kaizen.config.ts              # Server URL, auth token, model config, GitHub token
├── CLAUDE.md                     # Kaizen's own skills and context (dogfooding)
└── README.md
```

---

## Dashboard Views

- **/** — Pending suggestions (high-bar only)
- **/projects** — All spawned OSS projects + live metric status
- **/patterns** — Pattern library (what Kaizen has learned about your workflow)
- **/rfcs** — RFC review and approval queue
- **/history** — Full suggestion history

---

## First Build Tasks for Claude Code

1. **Discover** where Claude Code stores logs, hooks config, and skills on this machine
2. **Parse** the last 7 days of sessions into normalised `Observation` records
3. **Scaffold** the monorepo — Bun workspaces: `apps/server`, `apps/cli`, `apps/mcp`, `packages/shared`
4. **Set up** PostgreSQL with Drizzle ORM — schema for all six core entities + migrations
5. **Wire up** Vercel AI SDK with Anthropic as the default provider
6. **Write** the analysis prompt with explicit high-bar filtering logic
7. **Build** the minimal dashboard: suggestions list + approve/dismiss
8. **Build** the minimal CLI: `kaizen push` and `kaizen pull`
9. **Scaffold** the MCP server with a first tool: `get_suggestions`
10. **Add** Cloudflare Tunnel config and deployment notes to README

**Start with steps 1 and 2.** Everything depends on understanding what data is actually available
from Claude Code on this machine before building anything else.

---

## On Being OSS

Kaizen is itself one of the projects it would suggest. It exists because a real developer hit real
friction and built the obvious tool that was missing. Every project it spawns follows the same
principle: born from genuine need, built in the open, useful to anyone doing serious agentic work.

The goal isn't a personal productivity tool. It's a methodology — and Kaizen is the first proof of it.
