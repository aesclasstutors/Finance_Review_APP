
data/
dist/
sea-prep.blob
node_modules/
*.db
*.db-wal
*.db-shm
initial-credentials.txt

# Manik Finance Web

Offline-first finance approvals for a residential school: a **single Windows `.exe`** that serves a mobile web UI, a sync API and a tamper-evident audit trail. No installer, no cloud, no internet needed.

Built for Manik Public School (about 1,000 students, 300 staff), but the cost centres, limits and roles are all configurable.

![Node](https://img.shields.io/badge/node-%E2%89%A522.13-green) ![SQLite](https://img.shields.io/badge/SQLite-WAL-blue) ![Dependencies](https://img.shields.io/badge/runtime%20deps-0-brightgreen)

## Why

Spending on a campus is spread across houses, plumbing, electrical/AC, dhobi, stores/mess, transport and labour, and approvals happen on phones over patchy Wi-Fi. This app answers three questions:

1. **Who may approve this?** Requests are routed automatically.
2. **Can anything be hidden or split?** Policy gates flag it.
3. **Can the record be altered later?** Every action is hash-chained.

## Features

| Area | What it does |
|---|---|
| **Routing** | `FINANCE → PRINCIPAL → TRUSTEE` by amount, with manual escalation |
| **Split-bill guard** | Same-vendor bills within 48 h are summed and re-routed, including earlier bills |
| **Budget control** | Monthly budget per cost centre; overrun warning and forced escalation |
| **Borrowing / client-linked** | Blocked until valid repayment terms exist; Trustee-level approval |
| **Transparency** | Reason code required on every decision and sync batch; `CONFLICT_HOLD` when approvals and declines clash |
| **Offline sync** | Phone queue, server-to-server mesh and a phone "courier" between sites, all idempotent |
| **Audit** | SHA-256 hash chain, append-only triggers, `audit.csv` export |

**Cost centres and zones:** Houses, Plumbing, Electrical/AC condenser, Dhobi, Stores & Mess, Transport, Labour, Client/inter-fund liabilities.

## Architecture

```
 Phones / PCs ──HTTP──►  manik-finance-web.exe  ◄──/mesh/relay──►  other nodes
 (web UI, offline queue)  ├─ Web UI        GET /                    (LAN / WAN / hotspot)
                          ├─ Event API     /events/batch, /events/since
                          ├─ Policy engine deterministic rebuild from events
                          ├─ SQLite (WAL)  events, requests, audit
                          └─ Audit chain   SHA-256, append-only
```

* **Event-sourced:** all changes are immutable events with a client-generated `event_id`, so retries and replays are harmless.
* **Deterministic:** request state is rebuilt from the event log, so every node reaches the same result whatever order events arrive in.
* **Packaged** as a Node.js Single Executable Application. It uses only Node built-ins (`node:sqlite`, `node:http`, `node:crypto`).

## Quick start

```bash
node server.js --port 8787 --node-name Office     # development
npm test                                          # 50 end-to-end checks
```

On first run it prints the LAN URLs and writes `data/initial-credentials.txt` with random PINs and the mesh key. **Change the PINs and delete that file.**

### Build the Windows executable

Requires Node.js 22.13+ x64 (from nodejs.org) on a Windows PC:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
# -> dist\manik-finance-web.exe
```

On Linux or macOS, `./build.sh /path/to/win-x64/node.exe` cross-builds with the same Node version.

## Configuration

| Flag | Meaning |
|---|---|
| `--port`, `--host` | Listen address (default `0.0.0.0:8787`) |
| `--data-dir` | Database folder (default `./data`) |
| `--node-name` | Label shown in the UI and audit |
| `--peer <url>` | Sync peer, repeatable |
| `--mesh-key <key>` | Join an existing mesh |
| `--sync-secs` | Peer sync interval, `0` = off |

## API summary

| Endpoint | Purpose |
|---|---|
| `GET /` | Mobile web UI |
| `POST /events/batch` | Idempotent ingest; needs `batch_id` and `reason_code` |
| `GET /events/since?lid=N` | Pull events after a cursor |
| `POST /mesh/relay` | Push and pull in one call; for servers and couriers |
| `GET /export/audit.csv` | Full audit export |
| `GET /audit/verify` | Re-verify the hash chain |

Full list and event format: see [docs](docs/API.md) *(or the table in the project README)*.

## Policy rules

* Default limits: Finance up to ₹10,000, Principal up to ₹50,000, above that Trustee. The Trustee can change them.
* Over budget → at least Principal; over 125% → Trustee.
* Borrowing, client advances and inter-fund transfers need a future due date, a repayment source and a repayment amount of at least the principal.
* Two opposite decisions made without seeing each other → `CONFLICT_HOLD`. Only a Trustee resolve, with a reason code, clears it.

## Security notes

* PINs are hashed with scrypt, login is rate-limited, tokens are HMAC-signed.
* Plain HTTP is intended for a closed campus network. Use a VPN or TLS reverse proxy for WAN links.
* Keep the mesh key secret. Anyone holding it can inject events, which the audit marks with their source.
* Never commit `data/`; `.gitignore` already excludes it.

## Limitations

* Seed houses and budgets are placeholders.
* Users are per node; create the same users on every node.
* Each node keeps its own audit chain; event content is cross-checked by hash.
* `node:sqlite` is experimental in Node 22.

## Contributing and licence

Run `npm test` before every pull request. Add your chosen licence file (for example MIT) and update this section.
