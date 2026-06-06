# Paschal Wiki

> **Paschal** (PASS-kəl) — a self-hosted dead-man's switch for your digital estate.

You seal letters, credentials, and instructions inside encrypted vaults. While you keep checking in, the vaults stay locked. When check-ins stop — because you are incapacitated, unavailable, or gone — a cooling-off window opens. If nobody cancels it in time, the vault releases to the people you named.

---

## Getting started

| | |
|---|---|
| **[How it works](How-it-works)** | The full lifecycle from setup to release — no technical knowledge required |
| **[Self-hosting guide](Self-hosting)** | Docker Compose quickstart, environment variables, backups, and TLS |
| **[Architecture](Architecture)** | System components, state machines, and Mermaid diagrams |
| **[API reference](API-reference)** | Full HTTP API — endpoints, request/response shapes, auth |

---

## Quick links

- **Managed hosting** — [pascal.app](https://pascal.app) offers a fully managed version with backups and upgrades included
- **Source code** — [github.com/Paschal-App/Paschal](https://github.com/Paschal-App/Paschal)
- **Report a bug** — [open an issue](https://github.com/Paschal-App/Paschal/issues)
- **Security disclosure** — read [SECURITY.md](https://github.com/Paschal-App/Paschal/blob/main/SECURITY.md) before opening a public issue

---

## Key concepts

**Principal** — the person who owns the vaults and checks in.

**Vault** — a container for letters, with its own recipient list and cooling-off window.

**Letter** — a sealed piece of content: text, credentials, files, or a will locator. Encrypted at rest with AES-256-GCM.

**Check-in (heartbeat)** — a signal that resets the countdown. Can come from the web app, CLI, Apple iCloud Shortcut, bank webhook, or a buddy attestation.

**Cooling-off window** — the grace period after check-ins lapse (default 14 days). Cancel from the dashboard to prevent release.

**Co-Steward** — a trusted deputy who can view vault status and cancel a cooling-off on your behalf.

**Buddy** — a contact who receives periodic check-in requests and can raise a signal if you seem unreachable.

**Drill** — a rehearsal release that tests the full flow (email delivery, claim page, attachments) without committing real content.

---

## Vault states

```
ACTIVE → SUSPICIOUS → ALERT → COOLING_OFF → RELEASING → RELEASED
```

The switch escalates through states as independent signal sources confirm silence. A single missed check-in alone is not enough to trip it.

---

## Data and backups

Two Docker volumes hold everything:

- `postgres_data` — the database
- `beacon_data` — encrypted attachments **and `kms.key`, the encryption key**

**If `kms.key` is lost, every letter is permanently unrecoverable.** Back up both volumes together, off-server.

See the [self-hosting guide](Self-hosting#backups) for backup procedures.

---

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](https://github.com/Paschal-App/Paschal/blob/main/CONTRIBUTING.md).

Paschal is licensed under the **GNU Affero General Public License v3.0 or later**. If you run a modified version as a network service, the AGPL requires you to offer your users the corresponding source.

