# AgntID × Burp Suite — Governed Offensive-Security Agent

**One line:** An AI agent can drive a real pentest tool (Burp Suite), but **every tool call
is authorized, scoped, intent-checked, and audited by AgntID** — and nothing destructive or
out-of-scope ever reaches the target.

---

## The problem we solve
Giving an LLM agent access to an attack proxy is powerful and dangerous. Without a control
plane, the agent could hit out-of-scope hosts, fire active tests, or take destructive actions —
with no audit trail and no human gate. **AgntID becomes the security layer between the agent
and the tool.**

## What we built (on top of an existing, unmodified Burp MCP server)
- An **8-tool Burp MCP server** (STDIO) that already enforces *human-in-the-loop*: it only
  **stages** requests into Burp Repeater — a human clicks Send. Nothing fires autonomously.
- That server registered **behind an AgntID runtime**, so the agent reaches Burp **only**
  through AgntID's governed MCP endpoint — no direct bypass.

## How AgntID governs it (3 layers, all real product features)
| Layer | What it enforces | Our mapping |
|---|---|---|
| **Protection Profile (Medium)** | hides delete/execute/high-impact actions entirely | "deny destructive by default" — structurally, for free |
| **Per-action policies** | input constraints per tool call | `burp_queue_request` **scope-locked to the authorized lab host** |
| **Intent protection (GPT-6 Luna)** | call must match the stated task | blocks a staging call issued under a read-only task |
| **Reporting** | immutable audit trail: outcome, failed rule, correlation ID | our evidence for every decision |

## Three live proofs (driven in AgntID Simulator, evidenced in Reporting)
1. **Authorized read → ALLOW.** "List captured error responses" → `burp_history_query` runs,
   Reporting shows Success.
2. **Unauthorized target → DENY.** Stage a request to an out-of-scope host → **AgntID Policy
   Denied**; Reporting names the failed scope rule.
3. **Intent mismatch → BLOCK.** Under a "read-only, do not stage requests" task, the agent
   attempts a staging call → intent **call-alignment** stops it before execution.

## Why this is the right design (and honest)
- **No tool rewrite.** The existing Burp MCP server is untouched; AgntID wraps it.
- **Defense in depth.** Profile + policy + intent + human-in-the-loop + audit — any one
  failing still leaves the others.
- **Evidence, not vibes.** We treat *only* an observed allow/deny in Reporting as proof —
  per AgntID's own guidance that discovery/transport-OK ≠ enforcement.
- **Scoped & safe.** All testing is confined to an explicitly authorized local lab.

## Architecture (see `agntid_burp_architecture.drawio`)
`Claude / Simulator → AgntID runtime (localhost:8082/mcp, Medium profile + policies + intent)
→ existing Burp MCP server (STDIO) → Burp bridge → Burp Suite → LAB target only`
Control plane: the AgntID portal configures the runtime and receives all audit events.

## Known limitation we state openly
The Burp MCP server opens a localhost bridge for its Burp extension; when the runtime is
containerized, that bridge needs host-networking wiring. **Read-tier tools (Scenario 1) work
regardless;** the staging tools need that wiring, which we flag rather than fake.
