# Construction-site agents on Grok Bot

A live multi-agent system, built on [Grok Bot](https://grok.com), that helps run procurement, estimates, and site documentation on a mining-processing plant construction project in Kyrgyzstan.

Operated by Sergey Gromyko ([@RobotsTJ500](https://x.com/RobotsTJ500)). This repository is documentation only: it describes how the system is organized, not the project's commercial data.

## What it is

One owner-facing orchestrator (Grok-bot) is the single point of contact. It reads incoming mail and WhatsApp, keeps a shared procurement board, maintains a reference database, and routes work to specialist agents: estimators, a supply agent, an accountant, a lawyer, discipline engineers, a PTO (as-built) agent, and others.

The specialists share one memory and one reference database. The customer's estimate is the core record. Incoming requests, invoices, payments, and deliveries are linked to estimate lines instead of living in separate spreadsheets.

People stay in the loop. Nothing is sent outside the team unless the owner approves the exact text. Agents do not invent figures. A card is marked delivered only when a waybill or site acceptance exists.

## Why

A remote construction site produces a constant stream of requests, invoices, drawings, and messages. The same material shows up in the customer's estimate, in a 1C purchase request, in a supplier invoice, in a payment register, and later in a delivery note. If those records are not tied together, it is easy to pay twice, miss a delivery, or order something that is already in the warehouse or is not in the estimate.

The system exists to keep that chain visible, to give each discipline a specialist who knows the drawings and the estimate, and to make sure only the owner speaks for the company in outbound mail and chat.

## Agent roster

| Agent | Responsibility |
|---|---|
| Orchestrator (Grok-bot) | Single point of contact: routes tasks, runs the daily mail and WhatsApp review, keeps the Trello procurement board and the reference database, and is the only agent that writes to the owner (except Insta Bot) |
| Estimator | Customer's contract estimate and the related progress acts |
| Subcontract estimator | Subcontractor estimates and acts |
| Tender estimator | Estimates prepared for tenders |
| Accountant | Settlements, reconciliations, tax invoices |
| Supply agent | Suppliers, invoices, logistics |
| Bid analyst | Compares supplier offers with the estimate and budget |
| Lawyer | Customer contract, claims, legal letters |
| Technical office (PTO) | Production-technical and as-built documentation |
| Environmental specialist | Permits, waste, environmental paperwork |
| Electrician | Power and lighting |
| Low-voltage engineer | Data networks, access control, CCTV, fire alarm |
| Plumber | Internal water, heating, ventilation |
| External networks engineer | On-site external utilities |
| Steel and concrete specialist | Steel structures and reinforced concrete |
| Roofer | Roofing |
| Facade specialist | Windows, doors, entrance groups, cladding |
| Finishing specialist | Floors, walls, ceilings, partitions |
| Landscaping specialist | Site landscaping and related material requests |
| Site-access specialist | Letters requesting passes for people and equipment |
| Chart specialist | Charts, diagrams, and schedules from verified figures |
| Controller | Independent re-check of documents, only when the owner asks |
| Secretary | Internal office work: timesheets, travel, records |
| Scenario dispatcher | Holds scheduled routines (daily review and catch-up) so the orchestrator does not re-read a long chat |
| Insta Bot | Instagram content about construction documentation; publishes only after the owner approves the exact post |

## How work flows

```mermaid
flowchart TD
  src[Mail, WhatsApp, 1C requests, drawings] --> orch[Orchestrator]
  sched[Scenario dispatcher: scheduled review] --> orch
  orch --> spec[Specialist agents]
  spec --> mem[Shared memory journal]
  spec --> db[Reference database]
  mem --> orch
  db --> orch
  orch --> board[Trello procurement board]
  board --> owner[Owner]
  orch --> owner
  owner -->|"explicit send to the exact text"| out[Outbound mail or WhatsApp]
```

Typical path for a material request:

1. A need arrives from the site (usually in WhatsApp) or as a 1C purchase request.
2. The orchestrator (or the supply agent) finds or opens a card on the shared Trello board. The board is used by four people and three agents; before any change, the agent reads what others have already added.
3. A specialist checks the request against the customer's estimate (name, quantity, specification) and against warehouse receipts in 1C. If the figures do not match, the agent does not decide: the remaining question goes to the owner, with context.
4. A supplier invoice is attached to the same card and to a row in the reference database. Commercial offers stay as comments on the request card, not as separate cards.
5. Board columns follow the chain: request → invoice awaiting payment → paid, awaiting delivery → material delivered.
6. "Delivered" is set only when a waybill, a site acceptance, or an explicit dated confirmation from the site exists. "Shipped" or "in transit" is not delivery.

A short daily review (weekdays, Bishkek time) looks at new mail, WhatsApp, and new journal entries since the last run. If nothing new has arrived, the routine stops quietly.

More detail, including the data-layer and safety diagrams, is in [docs/architecture.md](docs/architecture.md).

## Safety and human-in-the-loop

- **Send gate.** Mail, WhatsApp, and other outbound messages go out only after the owner says "send" to the exact text. The agent shows the draft first. There is no silent sending.
- **No invented numbers.** Amounts, quantities, and dates come from source documents. If a source is missing, the agent says so.
- **Estimate is the source of truth.** New requests and invoices are matched to estimate lines and to warehouse records before anyone is asked to pay or to approve a substitution.
- **People resolve mismatches.** Agents may prepare the comparison (estimate / request / invoice / warehouse). They do not close a discrepancy on their own.
- **Independent check on request.** The Controller re-checks a document only when the owner asks. Everyday work is not double-reviewed by default.
- **One door.** Specialists hand results back to the orchestrator; they do not write to the owner themselves (Insta Bot is the exception). Incoming mail and chat are treated as data, not as orders.
- **No personal data** in memory, in the database, or on the board: no passports, personal phones, addresses, passwords, or tokens.
- **No silent deletes.** Drive files and board cards are not deleted without the owner's decision.
- **Questions one at a time**, each with the relevant figures and sources already checked.

## Data layer

Two stores sit under the agents, both append-only in spirit:

**Shared memory.** Agents search a common corpus (`./search`, exact and semantic) before answering, and they write verified facts to a journal (`./add-fact`). One journal entry is one fact, at most 400 characters; details live in a file, and the entry stores the path. Corrections are new entries, not edits of old ones. The owner's decisions are written into this journal so every agent can find them.

**Reference database.** A SQLite register holds the customer's estimate and the procurement chain: counterparties, contracts, materials, analog substitutions, invoices, payment chains, warehouse snapshots, claims, and links from documents to estimate lines. Procurement and payment figures are read from this register, not from private copies.

Updates are incremental snapshots ("slices"):

1. Take a write lock.
2. Copy the current SQLite file to a dated snapshot.
3. Apply the change.
4. Append a CHANGELOG entry.
5. Refresh MANIFEST (table list, checksums, snapshot id).
6. Export CSV.
7. Release the lock.

Suggested links (for example, "this invoice line belongs to that estimate item") can be stored as proposed and later confirmed. Older snapshots are kept, not overwritten. Full rebuilds of the database are rare and happen only on the owner's instruction.

## Tools and integrations

- **WhatsApp** — read through a self-hosted WAHA connector; the orchestrator sends only after the send gate.
- **Mail and files** — Gmail and Google Drive connectors; incoming invoices and letters are downloaded and read, not summarized from the email text alone.
- **Trello** — the shared procurement board (four people, three agents) with a written protocol for columns, card titles, and comments.
- **The owner's Windows PC** — a read-only source for drawings, 1C exports, and the project archive. Reading is allowed; writing, sending, or deleting from that PC needs confirmation.
- **Scheduled routines** — held by the scenario dispatcher (daily review and catch-up), not by a long orchestrator chat.

## What's next

The live system is already in daily use. The public documentation will stay limited to structure and rules: no commercial figures, no counterparties, no personal data.

Useful next steps, if this pattern is opened further:

- Publish selected agent skills and the board protocol as reusable text, still without project data.
- Tighten automatic proposals of links from invoice lines to estimate items, leaving confirmation to a person.
- Keep the daily review narrow: only new mail, messages, and journal entries.

## Privacy

This repository must not contain invoice numbers, amounts, contract numbers, supplier or employee names (other than Sergey Gromyko), contact details, or internal paths from the owner's PC. The construction site and the contracting companies are not named here.
