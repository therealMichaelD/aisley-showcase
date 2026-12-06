<p align="center"><img src="assets/aisley-logo.png" alt="Aisley" width="480"></p>

# Aisley: verifiable receipts for AI-agent activity

Aisley gave startups a verifiable record of what their AI agents did. Every model call, tool action, policy decision and human approval became a signed, tamper-evident receipt. When a model error or hallucination created legal or operational risk, a team could show exactly what happened, without storing raw sensitive data.

I built Aisley with a partner in Toronto from June to September 2026, working across product and engineering. This repo is a public overview; the code stays private. More on [michaeldang.me](https://michaeldang.me/products/aisley).

## The problem

When an AI agent makes a mistake, a company needs proof of what the model saw, which tools it called, which policies applied and who approved the action. Logs are easy to edit and often hold the sensitive data a company would rather not keep.

The first users we designed for were startups putting AI agents into real workflows, such as customer-support refunds.

## How it works

```mermaid
flowchart LR
    A["Agent app<br/>(OpenAI or Anthropic calls)"] --> B["Aisley SDK<br/>TypeScript or Python"]
    B -->|"hash inputs and outputs locally,<br/>sign with Ed25519"| C["Ingestion API<br/>auth, idempotent retries,<br/>replay detection"]
    C --> D[("PostgreSQL<br/>chained receipts")]
    D --> E["Verification API"]
    D --> F["Dashboard and CLI"]
    D --> G["JSON audit export"]
```

1. **Capture:** the SDKs record model and tool calls and hash inputs and outputs on the customer's side, so raw data never leaves.
2. **Sign:** each receipt uses deterministic serialization, SHA-256 hashing and Ed25519 signing, and is chained to the one before it, so any edit or gap shows up.
3. **Ingest:** authenticated APIs accept receipts with idempotent retries and replay detection.
4. **Verify:** verification APIs, a Next.js and PostgreSQL dashboard, a CLI and JSON audit exports let a team prove what happened.

## What we built

- The receipt contract covering model calls, tool actions, policy decisions and approval evidence
- TypeScript and Python SDKs with OpenAI and Anthropic integrations
- Authenticated ingestion and verification APIs
- A Next.js and PostgreSQL dashboard, a CLI, Docker packaging and AWS infrastructure in Terraform
- Customer-support refund workflows as end-to-end examples
- 414 passing automated tests across TypeScript and Python

## What we learned

- We built and demoed the MVP to multiple prospective companies.
- We ran discovery with 5 companies on expanding into compliance. Lower-cost incumbents already served that need, so we kept the product focused on verifiable records of AI-agent activity.
- We wound the company down in September 2026.

## Stack

TypeScript · Python · Next.js · PostgreSQL · Docker · AWS · Terraform
