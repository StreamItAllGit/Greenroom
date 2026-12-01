# Project Charter: Greenroom

- **Studio / Group:** `Personal`
- **Project Lead:** `Stream`
- **Role & Cluster:** `product` · `Mother Suite` (`SIS`, `v0.3.0`)
- **Last Reviewed:** `2026-11-30`

---

## 1. Identity & Mission

Local-first Windows desktop companion and mobile PWA for media/game cataloging, optional pantry and nutrition planning, creator release buffer tracking, and dual Model Context Protocol (MCP) automation backed by SQLite WAL.

### Core Value Pillars
- **Modular Workspace Domains:** Enable only the tools you want via **Settings -> Modules & Profiles** or the **First-Run Setup Wizard**. **Catalog** (`catalog`) is enabled by default on fresh installs, while **Kitchen & Macro Planner** (`kitchen`) and **Creator Studio & Agent Drops** (`studio`) are opt-in. Turning a module off hides its views and pauses its scheduled tasks while preserving all saved SQLite rows.
- **Cross-Service Game & Media Deduplication:** Resolves owned titles across Infinite Backlog, owned PriceCharting exports, Steam, RetroAchievements, Plex, books, and local disc/ROM backups via canonical `dedup_key` identities (`<platform>::<title_slug>::<edition_or_standard>`), multi-copy discrepancy detection (`Set A vs Set B` Comparator), and separated personal, critic, and audience ratings.
- **Redump & No-Intro Checksum Verification:** Ingests Logiqx XML / ClrMamePro `.dat` catalogs, collapses multi-track `.cue` + `.bin` disc sets into single entries with Track 1 verification, and optionally reuses verified `.hash` sidecars or `collection_manifest.csv` caches.
- **6-Stage Idempotent Database Healer (`heal-db`):** Creates an automatic compressed `.7z` snapshot before verifying integrity, normalizing legacy statuses and platforms, merging cross-service duplicates with foreign-key remapping, resyncing copy counts, and running `PRAGMA optimize`.
- **Optional Kitchen & Creator Studio:** Track Fridge, Pantry, and Freezer inventory with waste tiers, OpenFoodFacts barcode lookup, and built-in daily macro presets (`Standard Daily`, `Active / Shift Worker`, `Fitness / Cut`, or `Custom`), alongside channel release buffer tracking, weighted series rotation pools, review queues, and validated AI drop staging (`drops/agent_queue/`).

---

## 2. Explicit Non-Goals & Hard Boundaries

1. **Production & Data Isolation:** Automated tests and development runs execute strictly against isolated temporary directories (`--data-dir`, `--config`, `--log-dir`, `--port 0`) without mutating live user deployments.
2. **Zero Scope Creep Inside Active Milestones:** Secondary ideas and post-milestone enhancements route to Upcoming Milestones or the Icebox in [ROADMAP.md](../../ROADMAP.md) rather than destabilizing active builds.
3. **Zero Silent Secret or PII Exposure:** Credentials, tokens, and workstation-private paths remain strictly outside version control and release packages.

---

## 3. Engineering & Design Heuristics

- Reuse proven studio SDKs (`Foundation`, `OddlotKit`, `reEngine`) and clean modular slices (`<= 250–400` code-only SLOC) before introducing net-new infrastructure.
- Keep documentation (`README.md`, `FEATURES.md`, `ROADMAP.md`, `CHANGELOG.md`, and `Dev/docs/`) synchronized in lockstep with shipped code on every version cut.

---

## Department Ownership & Delegation (Tier 3 Project Roster)

Inherits Tier 1 (`47_DEPARTMENTS_AND_OWNERSHIP.md`) and Studio Tier 2 (`Personal/_PersonalBible/P08_DEPARTMENTS_AND_OWNERSHIP.md`). Strictly 1 Accountable Lead per active department; unused departments carry an explicit `N/A` reason.

| ID | Department | 1 Accountable Lead | Delegated Sub-Duties & Helpers |
| :--- | :--- | :--- | :--- |
| `DEP-01` | Executive Vision & Governance (EXEC) | Stream | Portfolio ops rollup & compliance prep (Miles) |
| `DEP-02` | Project Management & Scheduling (PM) | Stream | Milestone pacing & state parity (Miles) |
| `DEP-03` | Research, R&D & Prior Art (RND) | Miles | Genre/product direction & greenlight calls (Stream) |
| `DEP-04` | Product & Game Design (DESIGN) | Stream | Living DESIGN*.md stewardship & systems math (Miles) |
| `DEP-05` | World, Narrative & Copy (NARRATIVE) | Stream | Copy drafting, _TellusBible lockstep & anti-slop review (Miles) |
| `DEP-06` | Visual Art & Brand (ART) | Stream | Asset pipelines, lossless renders & budgets (Miles) |
| `DEP-07` | Audio & AV Signal (AUDIO) | Miles | Creative audio & music taste sign-off (Stream) |
| `DEP-08` | UI/UX & Controls (UX) | Miles | Layout, feel & accessibility sign-off (Stream) |
| `DEP-09` | Systems & Software Architecture (ARCH) | Miles | Architectural scope & boundary review (Stream) |
| `DEP-10` | Core Engineering & Builds (ENG) | Miles | Zero-warning 250/400/600 SLOC builds; milestone sign-off (Stream) |
| `DEP-11` | Data, Schemas & Persistence (DATA) | Miles | Schema collision /grill-me decisions (Stream) |
| `DEP-12` | Performance & Optimization (PERF) | Miles | Target hardware & performance budget sign-off (Stream) |
| `DEP-13` | Quality Assurance & Testing (QA) | Miles | Stage 2 Sandbox E2E & 2-tier logs; v1.0.0 playtest sign-off (Stream) |
| `DEP-14` | Security, Clean-Room & Bible Gates (SEC_GOV) | Miles | Public visibility flips & exception sign-off (Stream) |
| `DEP-15` | Release Engineering & Packaging (REL) | Miles | Release push approval on gated/public repos (Stream) |
| `DEP-16` | Documentation & Knowledge (DOCS) | Miles | Root Quartet, Manual Shelf & manual Notion syncs (Stream) |
| `DEP-17` | Website & Storefronts (WEB_STORE) | Miles | Storefront pricing & reveal approval (Stream) |
| `DEP-18` | Marketing, Positioning & PR (MKT) | Miles | Trailers, positioning & Reveal Gate sign-off (Stream) |
| `DEP-19` | Socials, Community & Merch (SOC_COMM) | Miles | Explicit publish/blast & merch SKU approval (Stream) |
| `DEP-20` | Pre-Launch Analysis & Readiness (PRE_LAUNCH) | Miles | Final launch Go/No-Go decision (Stream) |
| `DEP-21` | Post-Launch Analysis & Live Support (POST_LAUNCH) | Miles | Minor/major roadmap prioritization (Stream) |
| `DEP-22` | Legal, Finance & Business Ops (BIZ_LEGAL) | Miles | Bank/payout execution, filings & legal signatures (Stream) |
