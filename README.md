SpendGraph
Policy-guarded agent purchasing, built on SERV Graph (OpenServ) and Kite Agent Passport.
SpendGraph lets an AI agent buy paid API services on its owner's behalf — but only inside a budget policy the owner controls. Every purchase decision, approval, refusal, and x402 receipt is recorded in an auditable ledger.
Built for the Kite × SERV Builder Rewards program (Dec 2026 – Feb 2027). All development and demos run on the Kite Passport sandbox / testnet with PIEUSD faucet tokens — no real funds are used.
How it works
Owner policy (budget, per-call cap, allowlist)
        │
        ▼
┌─────────────── SERV Graph workflow ───────────────┐
│  Scout agent ──► Policy agent ──► Executor        │
│  (discover &     (approve or      (pay via x402   │
│   compare paid    refuse with      in a Kite      │
│   services)       a reason)        Passport       │
│                                    spending       │
│                                    session)       │
└───────────────────────────────────────────────────┘
        │
        ▼
Auditable ledger (JSON): decisions, prices, receipts
Scout searches the Kite service catalog (ksearch) for paid services that fit the task and compares prices.
Policy checks the owner's rules: session budget, per-call price cap, and service allowlist. Anything outside policy is refused with a recorded reason — the agent never spends first and explains later.
Executor pays through x402 inside a Kite Passport spending session the owner approved with a passkey (sandbox PIEUSD during development).
Ledger exports every decision and receipt as JSON for audit.
Roadmap
Dec 2026 — MVP: three-node SERV Graph workflow end-to-end on sandbox, policy engine, receipt ledger, automated tests.
Jan 2027 — Real sessions & analytics: SERV Reasoning in the Policy agent, full spending-session approval flow, per-session spend reports, audit export.
Feb 2027 — Sellable workflow: expose SpendGraph behind an x402 trigger so other agents can pay to use it, one-command demo, architecture docs.
Stack
OpenServ: SERV Graph multi-agent workflow, SERV Reasoning
Kite: Agent Passport (kpass / ksearch), x402 payments, sandbox testnet (PIEUSD)
TypeScript, Node.js
Status
🚧 In development — December 2026 MVP in progress.
License
MIT
