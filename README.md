# STOS V2.1-FINAL

**Systematic Telegram Operations System** — a deterministic Telegram-native automation platform.

> Architecture State: **FROZEN** | Status: **PRODUCTION BASELINE**

---

## Stack

| Layer | Technology |
|---|---|
| Runtime | Deno |
| State | Deno KV |
| Transport | Telegram Bot API |
| Hosting | Deno Deploy |
| CI/CD | GitHub Actions |

---

## Governing Law

```
COMMIT → EFFECT
```

No external side effect may occur before a successful KV commit.

---

## Domains

| Domain | Role | Actions |
|---|---|---|
| OWNER | State Producer | A1–A11 |
| SYSTEM | State Reconciler | S1–S5 |
| PUBLIC | State Consumer | P1–P5 |

---

## Quick Start

### 1. Clone

```sh
git clone https://github.com/your-org/stos.git
cd stos
```

### 2. Configure

```sh
cp .env.example .env
# Edit .env — set BOT_TOKEN, OWNER_ID, CHANNEL_ID
```

### 3. Run locally

```sh
deno task dev
```

### 4. Register webhook

```sh
curl "https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=https://<your-deploy>.deno.dev"
```

### 5. Verify webhook

```sh
curl "https://api.telegram.org/bot<BOT_TOKEN>/getWebhookInfo"
```

---

## CI/CD

| Step | Command |
|---|---|
| Format | `deno fmt --check` |
| Lint | `deno lint` |
| Type check | `deno check src/main.ts` |
| Test | `deno test` |
| Deploy | Automatic on push to `main` |

---

## Secrets (GitHub → Settings → Secrets)

| Secret | Description |
|---|---|
| `BOT_TOKEN` | Telegram bot token |
| `OWNER_ID` | Owner's Telegram user ID |
| `CHANNEL_ID` | Target channel ID |
| `DENO_DEPLOY_PROJECT` | Deno Deploy project name |

---

## Architecture

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full blueprint.

### Thirteen Invariants

`I1` Stateless Runtime · `I2` KV Source of Truth · `I3` Commit→Effect ·
`I4` Owner/Public Isolation · `I5` Projection Isolation · `I6` O(1) Routing ·
`I7` Single Runtime · `I8` Telegram Only Transport · `I9` tx/* Append Only ·
`I10` Published Immutable · `I11` Scheduler Purge Only · `I12` Namespace ACL ·
`I13` Versionstamp Ordering

---

## Verification Scripts

```sh
deno task verify:routes
deno task verify:namespaces
deno task verify:invariants
```

---

## License

See [LICENSE](LICENSE).
