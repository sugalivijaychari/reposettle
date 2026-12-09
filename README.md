# RepoSettle

**Atomic DvP repo settlement on Canton.** Tokenized T-bills and cash, margin calls and collateral substitution, written in Daml against the CIP-56 token standard.

> **Status:** early. The design and the plan are here. Code lands milestone by milestone (see [Milestones](#milestones)).

## What it does

Two banks or funds trade **repo** (a sale and repurchase agreement, the main way institutions borrow cash against securities) using tokenized US T-bills as collateral:

1. **Issue assets.** A custodian issues T-bill tokens; a cash issuer issues a tokenized deposit. Both implement the CIP-56 interfaces (holding, transfer, allocation).
2. **Agree the trade.** A dealer proposes a repo to a money fund: collateral and quantity, cash amount, haircut, repo rate, start and end dates. The fund accepts.
3. **Opening leg.** Each side allocates its asset, and both legs settle in **one Canton transaction**: either both move or neither does (delivery versus payment).
4. **Mark to market.** A pricing service posts price marks. The margin engine compares collateral value after the haircut with the cash plus accrued interest.
5. **Margin call.** On a shortfall, a margin call opens with a deadline. The dealer meets it, settled atomically, or a missed deadline triggers close-out.
6. **Collateral substitution.** The dealer swaps one T-bill for another; both moves settle atomically.
7. **Closing leg.** At maturity, cash plus interest goes back to the fund and the T-bills go back to the dealer, again as one DvP.
8. **Privacy.** Each participant sees only its own trades. A second fund never sees the dealer's trade with the first.

## Parties

Each institution runs its own Canton participant node.

| Party | Role |
|---|---|
| `Custodian` | Issues tokenized T-bills |
| `CashIssuer` | Issues a tokenized deposit |
| `DealerBank` | Borrows cash, posts T-bills as collateral |
| `MoneyFundA`, `MoneyFundB` | Lend cash, receive collateral |
| `RepoOperator` | Runs the app: settlement and the margin engine |
| `PricingAgent` | Publishes collateral prices |
| `Regulator` | Optional read-only observer of trade summaries |

## Architecture

```mermaid
flowchart LR
  subgraph Canton["Canton LocalNet / DevNet (Global Synchronizer)"]
    P1["P1 Custodian + CashIssuer + Operator"]
    P2["P2 DealerBank"]
    P3["P3 MoneyFundA"]
    P4["P4 MoneyFundB"]
  end
  GW["ledger-gateway (Go)"] -->|JSON Ledger API v2| P1
  BOT["pricing-bot (Go)"] --> GW
  P1 --> PQS[("PQS / PostgreSQL")]
  PQS --> REC["positions-recon (Go)"]
  REC --> K[["Kafka"]]
  K --> ISO["iso20022-adapter (Java)"]
  REC --> UI["desk-ui (Next.js)"]
  UI --> GW
```

## Repositories

| Repository | What it holds | Status |
|---|---|---|
| [reposettle](https://github.com/sugalivijaychari/reposettle) | This overview, design decisions, LocalNet setup | started |
| [reposettle-daml](https://github.com/sugalivijaychari/reposettle-daml) | Daml contracts and Daml Script tests | started |
| `reposettle-ledger-gateway` | Go service: submits commands over the JSON Ledger API v2, idempotent with retries | planned |
| `reposettle-pricing-bot` | Go service: publishes price marks, triggers margin checks | planned |
| `reposettle-positions-recon` | Go service: positions and reconciliation from the Participant Query Store (PQS) | planned |
| `reposettle-event-stream` | Go service: settlement events to Kafka | planned |
| `reposettle-iso20022-adapter` | Java service: sese.023, sese.025 and colr.003 messages | planned, optional |
| `reposettle-desk-ui` | Next.js dashboard: each bank's view of the same trades | planned |

Each repository is created when its first code lands.

## Milestones

| Milestone | Build | Done when |
|---|---|---|
| **M0** Setup | Daml SDK; cn-quickstart LocalNet | LocalNet runs and the quickstart app opens |
| **M1** Assets | Instruments + CIP-56 registry for T-bills and cash | A test issues a T-bill and cash and moves both between parties |
| **M2** Repo + DvP | Repo proposal; atomic opening and closing legs | A test opens and closes a repo; both legs settle or neither does |
| **M3** Margin | Price marks, margin calls, close-out, substitution | Tests cover a met call, a missed call (close-out) and a substitution |
| **M4** Services | Go gateway and pricing bot; four-participant topology; privacy view in the UI | The UI shows one trade from four banks' views, each seeing only its own part |
| **M5** Data | PQS positions and reconciliation, Kafka events, Grafana | A planted break between ledger and books shows up in the report |
| **M6** Live | Canton DevNet; package upgrade v1 → v2 with open trades | Open trades survive the upgrade |
| **M7** Hardening | ISO 20022 adapter; security review; threat model | A settled trade produces a sese.023 message; the threat model is published |
| **M8** Launch | Docs, design records, demo video | The demo is live at `reposettle.vijay.one` |

## Design decisions

Recorded in [docs/adr](docs/adr):
- [0001: Build tokens on the CIP-56 interfaces](docs/adr/0001-cip-56-token-standard.md)
- [0002: One repository per service](docs/adr/0002-one-repository-per-service.md)

## License

[Apache License 2.0](LICENSE)
