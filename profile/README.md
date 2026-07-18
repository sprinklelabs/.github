# Sprinkle

> Developer cloud with on-chain billing, AI, smart wallets, relay, compute, storage, and automation under one API.

Sprinkle is a developer platform where every API call is metered with **cSPRINK**, an ERC-20 credit token on Robinhood Chain. Every spend is an on-chain transaction: auditable, tamper-proof, and portable.

---

## Repositories

| Repo | Description |
|------|-------------|
| [sprinkle-api](https://github.com/sprinklelabs/sprinkle-api) | Express 5 REST API, auth, AI, billing, wallets, relay |
| [sprinkle-dashboard](https://github.com/sprinklelabs/sprinkle-dashboard) | React dashboard, projects, AI studio, usage & billing |
| [sprinkle-site](https://github.com/sprinklelabs/sprinkle-site) | Marketing site and product documentation |
| [sprinkle-db](https://github.com/sprinklelabs/sprinkle-db) | PostgreSQL schema and Drizzle ORM migrations |
| [sprinkle-sdk](https://github.com/sprinklelabs/sprinkle-sdk) | TypeScript SDK, React Query client, and Zod schemas |
| [sprinkle-contracts](https://github.com/sprinklelabs/sprinkle-contracts) | Smart contracts, SprinkleCredits, DataRegistry, Payments |

---

## Architecture

```mermaid
flowchart LR
    subgraph Dashboard ["/app — React Dashboard"]
        direction TB
        overview["Overview"]
        projects["Projects"]
        ai["AI Studio<br/>chat · image · vision · transcribe"]
        wallets["Wallets"]
        relay["Relay"]
        compute["Compute"]
        files["Files"]
        domains["Domains"]
        billing["Billing"]
        keys["API Keys"]
        analytics["Analytics"]
        tasks["Tasks"]
        build["Build"]
    end

    subgraph API ["sprinkle-api — Express 5"]
        direction TB
        auth["auth<br/>nonce · verify · oauth"]
        aiRoute["ai<br/>chat · image · vision · transcribe"]
        walletsRoute["wallets"]
        relayRoute["relay"]
        computeRoute["compute"]
        storageRoute["storage + files"]
        domainsRoute["domains"]
        billingRoute["billing"]
        keysRoute["keys"]
        analyticsRoute["analytics"]
        tasksRoute["tasks"]
        buildRoute["build"]
    end

    subgraph Infra ["Infrastructure"]
        pg[("PostgreSQL")]
        gcs["Google Cloud Storage"]
    end

    subgraph Chain ["Robinhood Chain 4663"]
        credits["SprinkleCredits<br/>cSPRINK ERC-20"]
        registry["SprinkleDataRegistry"]
    end

    Dashboard -->|REST + SSE| API
    auth --> pg
    aiRoute --> pg
    aiRoute -->|spend| credits
    aiRoute -->|anchor| registry
    walletsRoute --> pg
    relayRoute --> pg
    computeRoute --> pg
    storageRoute --> gcs
    storageRoute --> pg
    domainsRoute --> pg
    billingRoute --> pg
    billingRoute -->|give| credits
    keysRoute --> pg
    analyticsRoute --> pg
    tasksRoute --> pg
    buildRoute --> pg
```

---

## What makes Sprinkle different

**On-chain billing.** Credit balances are ERC-20 token balances on Robinhood Chain, not database rows. Every AI call fires a spend() transaction. Users can audit every deduction on a block explorer. The platform cannot silently adjust your credits.

**One SDK, every primitive.** AI (streaming chat, images, vision, transcription), managed wallets, relay network, KV store, file storage, and compute jobs, all under a single authenticated API.

**Model-agnostic AI.** Route requests to GPT-4o, Claude 3.7, Gemini 2.5, or Llama 3.3, all priced in the same credits, all with the same on-chain proof of delivery.

---

## Stack

Node.js 24 · TypeScript 5.9 · Express 5 · React 18 · Vite · Tailwind v4 · Drizzle ORM · PostgreSQL · ethers.js v6 · Robinhood Chain (4663)

---

Built by [khaledzyn](https://github.com/khaledzyn)
