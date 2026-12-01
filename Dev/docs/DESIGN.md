# Product Design Document: Greenroom

- **Design Profile:** `DESKTOP_SUITE / LAB` (`SIS`)
- **Current Shipped Baseline:** `v0.3.0` (`Implemented`)
- **Active Target Horizon:** `v0.3.0` (`Locked for v0.3.0`)
- **Charter & Roadmap Anchors:** [CHARTER.md](CHARTER.md) · [ROADMAP.md](../../ROADMAP.md) · [ARCHITECTURE.md](ARCHITECTURE.md)

---

## 1. Product Vision & Core Capabilities

Local-first Windows desktop companion and mobile PWA for media/game cataloging, optional pantry and nutrition planning, creator release buffer tracking, and dual Model Context Protocol (MCP) automation backed by SQLite WAL.

### Shipped & Scoped Capability Pillars
- **Modular Workspace Domains:** Enable only the tools you want via **Settings -> Modules & Profiles** or the **First-Run Setup Wizard**. **Catalog** (`catalog`) is enabled by default on fresh installs, while **Kitchen & Macro Planner** (`kitchen`) and **Creator Studio & Agent Drops** (`studio`) are opt-in. Turning a module off hides its views and pauses its scheduled tasks while preserving all saved SQLite rows.
- **Cross-Service Game & Media Deduplication:** Resolves owned titles across Infinite Backlog, owned PriceCharting exports, Steam, RetroAchievements, Plex, books, and local disc/ROM backups via canonical `dedup_key` identities (`<platform>::<title_slug>::<edition_or_standard>`), multi-copy discrepancy detection (`Set A vs Set B` Comparator), and separated personal, critic, and audience ratings.
- **Redump & No-Intro Checksum Verification:** Ingests Logiqx XML / ClrMamePro `.dat` catalogs, collapses multi-track `.cue` + `.bin` disc sets into single entries with Track 1 verification, and optionally reuses verified `.hash` sidecars or `collection_manifest.csv` caches.
- **6-Stage Idempotent Database Healer (`heal-db`):** Creates an automatic compressed `.7z` snapshot before verifying integrity, normalizing legacy statuses and platforms, merging cross-service duplicates with foreign-key remapping, resyncing copy counts, and running `PRAGMA optimize`.
- **Optional Kitchen & Creator Studio:** Track Fridge, Pantry, and Freezer inventory with waste tiers, OpenFoodFacts barcode lookup, and built-in daily macro presets (`Standard Daily`, `Active / Shift Worker`, `Fitness / Cut`, or `Custom`), alongside channel release buffer tracking, weighted series rotation pools, review queues, and validated AI drop staging (`drops/agent_queue/`).
- **Dual MCP Hub (`greenroom-mcp` & `greenroom-web-mcp`):** Exposes 32 local stdio MCP tools and 16 HTTP/SSE Web MCP tools (`/mcp` and `/mcp-sse`) gated by active domain flags, with Web MCP writes strictly routed through `stage_drop_blob(auto_ingest=False)` staging.

---

## 2. User Workflows, Information Architecture & Resilience

- **High-Signal Dark Workspace:** Organizes primary workflows into scannable views with responsive desktop/mobile bounds (`0` horizontal overflow), clear status indicators, and keyboard-friendly navigation.
- **Local-First Persistence & Coexistence:** Stores runtime state atomically with `.bak` recovery, loopback-only HTTP/IPC bindings, and clean `--data-dir` / `--port` overrides.
- **Ecosystem Parity:** Integrates cleanly with sibling suite hosts and shared telemetry/task surfaces without spawning redundant background processes.

---

## 3. Data, Configuration & Failure-Mode Contracts

- **Configuration Precedence:** Explicit CLI flags (`--data-dir`, `--config`, `--log-dir`, `--port`) override environment variables, which override local workspace defaults—ensuring automated tests never touch live production state.
- **Graceful Degradation:** Missing optional inputs, offline endpoints, or corrupted local cache files surface clear recovery guidance rather than silent data loss or unhandled crashes.

---

## 4. Design Change Log

- **`2026-11-30` (`v0.3.0` -> `v0.3.0`):** Synthesized baseline living design specification from shipped architecture, feature registry, and roadmap horizons.
