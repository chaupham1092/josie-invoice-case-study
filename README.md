# Josie: Invoice Maker & Timer — Case Study

Flagship product: invoicing + time tracking for freelancers, with an AI assistant that can draft but never send without human approval.

[App Store](https://apps.apple.com/ke/app/josie-invoice-maker-timer/id6768082592?platform=ipad) · [Privacy](https://josieinvoice.netlify.app/#privacy)

## Problem

Freelancers lose time to invoice admin. AI agents could help draft invoices, but letting an AI send financial documents unsupervised is unacceptable. Josie pairs a full invoicing product with an MCP (Model Context Protocol) server so AI tools can work with invoice data behind a hard human-approval gate.

## Architecture

```mermaid
flowchart LR
  A[Expo mobile app] --> S[(Supabase backend)]
  B[React web app] --> S
  C[AI tools via MCP server] --> S
  S --> G{{Human-approval gate}}
  G -->|owner approves| D[Invoice sent]
  S --> R[Realtime sync]
  S --> P[RevenueCat Premium]
```

One Supabase backend serves mobile, web, and the MCP server: Google + Apple auth, row-level security, Realtime sync across devices, share-link RPCs, PDF export, and RevenueCat Premium with free-tier limits.

## Key engineering decisions

- **Human-approval gate enforced in the database:** a DB trigger blocks AI-initiated invoice sends until the owner approves — the safety rule does not depend on client or model behaviour.
- **MCP server hardening:** hashed API tokens, per-token rate limiting, and an audit log of AI actions.
- **Shared backend, three clients:** one data model and security policy set instead of three drifting implementations.
- **Testing:** 15 test files, including database tests against an in-process Postgres (PGlite).

## Stack

Expo SDK 54 · React Native · TypeScript · Vite/React web · Supabase (Auth, RLS, Realtime, Edge Functions) · RevenueCat · AdMob

## What I'd do next

Android release, deeper accounting integrations, and richer AI drafting with the same approval-gate model.

---
*Case study only: this repository contains documentation, not source code. The product code is private (commercial app). Architecture is described at a high level; a code walkthrough is available in interviews.*
