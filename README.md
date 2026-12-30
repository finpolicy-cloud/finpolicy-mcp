<div align="center">

<h1>FinPolicy MCP</h1>

<p>
  <strong>Fail-closed payment policy proxy &amp; Slack human-in-the-loop approvals for autonomous AI agents.</strong>
</p>

<p>
  <a href="https://finpolicy.cloud">
    <img src="https://img.shields.io/badge/MCP-Remote%20HTTP-0f172a?style=flat-square" alt="Remote MCP" />
  </a>
  <img src="https://img.shields.io/badge/Architecture-Fail--Closed-059669?style=flat-square" alt="Fail-Closed" />
  <img src="https://img.shields.io/badge/Auth-Bearer%20%2F%20Ed25519-0f172a?style=flat-square" alt="Auth" />
  <img src="https://img.shields.io/badge/HITL-Slack%20Approvals-0f172a?style=flat-square" alt="Slack HITL" />
  <img src="https://img.shields.io/badge/Status-Private%20Beta-2563eb?style=flat-square" alt="Private Beta" />
</p>

<p>
  <a href="https://finpolicy.cloud">Website</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#how-it-works">How It Works</a> •
  <a href="#security-guarantees">Security</a> •
</p>

</div>

---

Autonomous agents should not hold unrestricted credentials to payment APIs or corporate funds. **FinPolicy** sits between your AI agents and financial execution as a deterministic policy enforcement layer.

Every payment intent is evaluated against hard per-transaction and rolling 24-hour budgets before execution. High-value or sensitive actions automatically pause in a **Policy Hold** and route to your team in Slack for one-click cryptographic approval.

<!-- Uncomment once demo.gif is uploaded to the repository root:
<div align="center">
  <img src="./demo.gif" alt="FinPolicy Slack Policy Hold Demo" width="800" />
</div>
-->mcp, mcp-server, ai-agents, fintech, security, slack, human-in-the-loop

## Why FinPolicy

| Capability | What it enforces |
| :--- | :--- |
| **Fail-Closed by Default** | Database timeouts, malformed payloads, or missing policies always result in a hard deny — never a silent pass-through. |
| **Deterministic Spending Limits** | Hard per-transaction caps and rolling 24-hour workspace/agent budgets backed by transactional ledger locking. |
| **Slack Policy Holds (HITL)** | Actions exceeding auto-approve thresholds pause (`202 PENDING_APPROVAL`) and dispatch an interactive Approve/Reject card to Slack. |
| **Isolated Dry-Run Mode** | Test agent payment workflows end-to-end (including Slack holds) without ever consuming live 24-hour budgets. |
| **Immutable Audit Trail** | Full action ledger with idempotency keys, replay protection, and formula-injection-safe CSV audit exports. |

---

## How It Works

```mermaid
sequenceDiagram
    autonumber
    participant Agent as AI Agent (MCP Client)
    participant Proxy as FinPolicy Gateway
    participant Ledger as Policy & Ledger DB
    participant Slack as Slack Channel (HITL)

    Agent->>Proxy: Financial action request (Bearer / Ed25519)
    Proxy->>Ledger: Validate key, rate limit & 24h budget lock
    alt Within auto-approve limit
        Ledger-->>Proxy: COMMITTED (or DRY_RUN)
        Proxy-->>Agent: 200 OK — Approved
    else Exceeds threshold (Policy Hold)
        Ledger-->>Proxy: PENDING_APPROVAL
        Proxy->>Slack: Send interactive Approve / Reject card
        Proxy-->>Agent: 202 Accepted — Waiting for human approval
        Slack->>Proxy: Signed HMAC-SHA256 approval callback
        Proxy->>Ledger: Finalize hold & write audit log
    else Limit exceeded or system fault
        Proxy-->>Agent: 403 / 503 — Denied (Fail-Closed)
    end
```

---

## Quick Start

FinPolicy is hosted as a **Remote MCP Server (Streamable HTTP)** — no local runtime, Docker container, or wrapper required.

### 1. Obtain an MCP Token
FinPolicy is currently in **Private Beta**.
- Open the [FinPolicy Console](https://app.finpolicy.cloud) if you already have access, or [request a beta token](https://github.com/YOUR_ORG/finpolicy-mcp/issues/new?title=Early+Access+Request&body=Tell+us+briefly+what+you+are+building+with+AI+agents:) via GitHub Issues.
- Create an agent in **Dry-Run** mode, set your single-transaction and 24h limits, and copy the generated **MCP Bearer Token**.

### 2. Connect Your MCP Client

#### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "finpolicy": {
      "url": "[https://api.finpolicy.cloud/mcp](https://api.finpolicy.cloud/mcp)",
      "headers": {
        "Authorization": "Bearer YOUR_FINPOLICY_MCP_TOKEN"
      }
    }
  }
}
```

#### Claude Desktop / Remote MCP Clients
Configure a remote Streamable HTTP server with:
- **Server URL:** `https://api.finpolicy.cloud/mcp`
- **Authorization Header:** `Bearer YOUR_FINPOLICY_MCP_TOKEN`

<details>
<summary><strong>Using a legacy stdio-only MCP client?</strong> (Click to expand)</summary>

Bridge the remote endpoint locally using `mcp-remote`:

```json
{
  "mcpServers": {
    "finpolicy": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "[https://api.finpolicy.cloud/mcp](https://api.finpolicy.cloud/mcp)",
        "--header",
        "Authorization: Bearer YOUR_FINPOLICY_MCP_TOKEN"
      ]
    }
  }
}
```

</details>

---

## Security Guarantees

FinPolicy is engineered for financial infrastructure workloads, not prototype demos:

- **Cryptographic Request Integrity:** Scoped per-agent Bearer tokens on `/mcp` and Ed25519 request signing with raw-body SHA-256 verification on `/v1/actions`.
- **Verified Slack Callbacks:** Raw-body HMAC-SHA256 signature verification, strict 5-minute replay window, and explicit Workspace / Channel / Approver allowlists.
- **Abuse & DoS Protection:** Pre-DB per-IP rate limiting, PostgreSQL-backed per-key rate limiting, and strict 256 KiB payload limits (`413 Payload Too Large`).
- **Hardened Admin Console:** Enforced TOTP 2FA, strict Content-Security-Policy (CSP), secure `HttpOnly` cookies, and workspace-scoped RBAC.
- **Least-Privilege Infrastructure:** Isolated Cloud Run service accounts, scoped Secret Manager access, and bounded PostgreSQL connection/statement timeouts.

---

## Roadmap & Enterprise

- [x] Remote MCP Server (Streamable HTTP)
- [x] Slack Policy Holds (Approve / Reject) & Dry-Run Isolation
- [x] Ed25519 REST Gateway (`/v1/actions`) & Audit CSV Export
- [ ] Self-serve multi-tenant onboarding
- [ ] Custom webhook policy engines & multi-approver quorum rules

Building production AI agents that handle payments or need a dedicated self-hosted deployment? Visit [finpolicy.cloud](https://finpolicy.cloud), open an [Issue](https://github.com/YOUR_ORG/finpolicy-mcp/issues), or reach out at **sebastian@finpolicy.cloud**.
