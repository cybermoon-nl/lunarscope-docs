# ADR-004: Server-rendered dashboard with Tera and HTMX

**Status:** Accepted (2026-09-15, research SQ3; design document 2026-10-17; still valid, see [architecture-as-built.md](../architecture-as-built.md) section 7)

## Context

The dashboard shows findings per server to the owner or manager of a small
company (research SQ6 requirements: status per server within seconds,
description and fix on the same screen). It is served by the same master that
receives agent data. Constraints:

- One developer, one language ([ADR-001](001-rust-for-agent-and-master.md)).
- The master should install as one service ([ADR-003](003-sqlite-database.md)).
  A separate frontend build and a second deployment are exactly what we want to avoid.
- It holds security findings of customer servers, so it must be hard to attack
  (XSS, third-party scripts) and work without calling other sites.
- Needed interactivity is modest: auto-refresh, filters, a few dialogs.

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| **Tera templates + HTMX (chosen)** | HTML rendered by the master from the same binary. HTMX is a small library; the page is refreshed by plain HTTP requests returning HTML. No Node, npm or build step. Tera escapes output by default | Less interactive than a SPA. Some own JavaScript is still needed for things HTMX does not do |
| React (or another SPA) + a JSON API | Rich interactivity, big component ecosystem | Needs Node, a bundler and a `dist` directory to serve. Adds JavaScript or TypeScript as second language next to Rust. A second pipeline to keep secure (npm supply chain) |
| Grafana on top of the database | Ready-made dashboards | Separate service with its own configuration and users. Made for technical users, no security-specific interpretation; findings with a recovery step would need much set-up (research SQ6.2) |
| Static page or report only (Lynis style HTML) | Simplest | No multi-server overview, no live state (research SQ6.2) |

## Criteria and how the options scored

| Criterion | Tera + HTMX | React SPA | Grafana |
|-----------|-------------|-----------|---------|
| Extra services or toolchains on the build or the server | none | Node, npm, bundler | Grafana service |
| Languages in the project | 1 (Rust) plus templates | 2 | 1 plus Grafana config |
| Fit for non-technical users (the target group) | fully ours to design | fully ours to design | poor out of the box (research SQ6.2) |
| Works without internet or third-party hosts | yes (htmx is embedded in the binary) | possible with care | yes |
| Rich interaction | limited | high | high |

Measured or checked:

| What | Result | Source |
|------|--------|--------|
| PoC: master binary with Axum, SQLite, Tera | 12 MB, 17.4 MB idle RSS | research SQ3.3 |
| htmx | 2.0.11, 52 KB, embedded with `include_str!`, checked against npm's SHA-512 | [step 31](../phase-3-lunarscope-master/step-31-htmx-refresh.md) |
| Own JavaScript | `static/app.js`, about 11 KB (details panel, confirm dialog, copy button, "not saved yet" warning), only `textContent`, no `innerHTML` | [change 0.3.0](../phase-3-lunarscope-master/change-0.3.0-agent-management.md) |
| Fonts | system fonts, nothing loaded from Google | same, "Decisions" table |
| Refresh | `hx-trigger="every 30s"`; the master renders only the findings block for an HTMX request | [step 31](../phase-3-lunarscope-master/step-31-htmx-refresh.md) |

## Decision

Server-side rendering with Tera templates (`templates/*.html`) and HTMX for
refresh, filters and tiles. The page works on phones (tables become cards,
[fix 0.10.0](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md)),
in Dutch and English, with a light and dark theme.

## Consequences

Good:

- One binary, one language, no frontend pipeline. A dashboard change is a template change and a master release.
- Output is escaped by default (Tera autoescape); a `<script>` in a hostname is shown as text, tested ([test-report-security](../test-reports/test-report-security.md), S15).
- Pages are testable as plain strings in Rust route tests (hundreds of tests).
- The dashboard needs no outside host: it works on an internal network, and does not tell Google who uses it.

Bad, and accepted:

- Interaction that HTMX does not give needs own JavaScript. Two examples from
  the build: the browser's `window.confirm()` was silently answered "no" in
  the embedded browser, so the master got its own `<dialog>`; filters with
  several values needed a hand-written query string parser
  ([change 0.5.0](../phase-3-lunarscope-master/change-0.5.0-ui-feedback.md), second and third round).
- Each refresh asks the master for HTML, not a small JSON: fine for one admin, not designed for hundreds of viewers.
- Whether the dashboard is understandable for non-technical users has **not** been tested with SMBs yet (research SQ6.4 and the phase 4 usability test are still open: [test-plan-phase-4](../test-reports/test-plan-phase-4.md)). The choice of Tera and HTMX makes the dashboard possible; it does not prove it is usable.

## Evidence

- Research Document internship (V2.0): SQ3, section 4.1 (dashboard options), 4.3 (PoC), 4.4 (ADR per component, alternatives); SQ6, section 7.2 (Grafana and other dashboards), 7.3 (wireframes).
- Architecture Design Document (V1.0): section 7, ADR-002.
- PoC: [SQ3/master-poc](../../SQ3/master-poc/) (Tera template with severity badges).
- As built: [step 28 Tera templates](../phase-3-lunarscope-master/step-28-tera-templates.md), [step 31 HTMX refresh](../phase-3-lunarscope-master/step-31-htmx-refresh.md), [change 0.5.0 UI feedback](../phase-3-lunarscope-master/change-0.5.0-ui-feedback.md), [fix 0.10.0 (cards on phones)](../phase-3-lunarscope-master/fix-0.10.0-stuck-agent-updates.md).
