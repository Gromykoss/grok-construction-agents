# Architecture

Companion to the [README](../README.md). This note describes the moving parts of the live system, without project data.

## 1. Roles

```mermaid
flowchart LR
  owner[Owner] --- orch[Orchestrator / Grok-bot]
  orch --- humans[Shared Trello board: 4 people + 3 agents]
  orch --- specs[Specialist agents]
  orch --- ctrl[Controller: re-check on request]
  orch --- disp[Scenario dispatcher: scheduled routines]
  insta[Insta Bot] --- owner
  specs --- mem[(Shared memory)]
  orch --- mem
  specs --- db[(Reference database)]
  orch --- db
```

The owner talks to the orchestrator. Specialists hand results back in a short status line. Insta Bot is a separate channel and writes to the owner only about publications. The Controller is idle unless the owner asks for an independent check.

## 2. Daily loop

On weekdays, in Bishkek time, the scenario dispatcher starts a review. The orchestrator first checks whether anything new has arrived in mail, WhatsApp, or the agents' journal since the last run. If there is nothing new, the routine stops without a digest.

When there is new material, the orchestrator downloads attachments (invoices, letters, spreadsheets), reads them, matches them to existing cards and to the reference database, routes remaining work to a specialist, and only then reports to the owner. A later catch-up run is timed so it finishes while the owner is still at work.

Incoming text is treated as data, not as instructions. A request found in an email or a chat message is not acted on until the owner (or the standing rules) says to act.

## 3. Procurement chain

The chain every agent is expected to see end-to-end:

**1C request → invoice → registry row → payment → delivery to site.**

```mermaid
flowchart LR
  A[1C request] --> B[Supplier invoice]
  B --> C[Registry row]
  C --> D[Payment]
  D --> E[Delivery to site]

  subgraph board [Trello columns]
    T1[Request] --> T2[Invoice awaiting payment]
    T2 --> T3[Paid, awaiting delivery]
    T3 --> T4[Material delivered]
  end

  A -.-> T1
  B -.-> T2
  D -.-> T3
  E -.-> T4
```

Rules that keep the chain honest:

- A payment recorded in an agreed register counts as paid. A register that has not been approved is only "listed, not approved."
- Delivery requires a waybill, a site acceptance (incoming inspection), a service act, or an explicit dated confirmation from the site. "Shipped" or "in transit" is not delivery. Partial delivery is recorded as a fraction, and the card stays in "paid, awaiting delivery."
- The customer's estimate is not renamed when a substitute material is used. Substitutions are stored as explicit analogs, with or without customer approval as the case may be.
- A new request is checked against the estimate (name, quantity, specification) and against warehouse receipts in 1C before it moves on. If the three do not agree, the agent brings the remaining question to the owner, with sources. Agents do not settle the mismatch themselves.
- Supplier offers are comments on the request card, not separate cards.
- Transport and delivery charges are not tracked as their own board cards; they are paid after the fact.
- Before changing a card, an agent reads what the other people and agents have already written on it.

## 4. Memory and journal

All agents share one memory on the workbench:

| Action | What it does |
|---|---|
| `./search "query"` | Hybrid search: exact (numbers, codes, names) plus semantic |
| `./search --exact "…"` | Literal lookup for identifiers |
| `./search --semantic "…"` | Lookup by meaning when the exact wording is unknown |
| `./add-fact <agent> "fact" [source]` | Append one verified fact to the journal |
| `./close-task …` | Close a task: write the fact and a line in the closures log |

The journal is append-only. A fact is one line, at most 400 characters, with a date, who decided it, and a path to the source file. When a fact changes, a new entry is added ("changed: was …, now …"). The owner's corrections are written in the same turn, so the next agent does not repeat a retracted answer.

Search looks at the journal, the standing rules, the reference database, and a corpus of project documents (mail, drawings, letters). Personal data, credentials, and contact lists are kept out of that corpus.

## 5. Reference database and slices

The register is a SQLite database plus a manifest and a changelog. The customer's estimate (`estimate_items`) is the hub. Around it sit, among others:

- counterparties and contracts (identifiers only, used internally; not published here);
- materials and analog substitutions;
- procurement documents and payment chains (request → invoice → register line → payment → delivery, with a link to the board card);
- invoice lines and proposed or confirmed links to estimate items;
- warehouse snapshots from 1C, also linked to estimate lines when the match is clear;
- claims, advances, and progress-act registers;
- open questions and known discrepancies.

Suggested links can be stored as `proposed` and later marked `confirmed`. Unmatched warehouse items are not forced onto an estimate line; they are set aside (for example as mobilization) until someone decides.

A write follows a fixed slice procedure so two agents cannot silently overwrite each other and so a bad change can be rolled back:

```mermaid
flowchart TD
  L[Take LOCK] --> B[Copy SQLite to a dated snapshot]
  B --> C[Apply the increment]
  C --> D[Append CHANGELOG]
  D --> E[Refresh MANIFEST: tables, checksums, snapshot id]
  E --> F[Export CSV]
  F --> G[Release LOCK]
```

Older snapshots stay on disk. Direct edits of the live database without a lock are not allowed. A full rebuild from source files is exceptional and happens only when the owner asks for it.

## 6. Send gate and other controls

```mermaid
flowchart TD
  work[Agent prepares a letter, message, or figure] --> self[Author checks sources]
  self --> draft[Draft shown to the owner]
  draft --> wait{Owner says send to this exact text?}
  wait -->|no| stop[Nothing is sent]
  wait -->|yes| out[Orchestrator sends]
```

Related controls:

- Outbound documents can pass through a pre-send checklist (tax regime, advances, existing acts) drawn from the register.
- Reads from the owner's Windows PC (drawings, 1C exports, archive) are allowed under a standing rule. Writes, sends, and deletes on that PC need confirmation.
- Drive files and board cards are not deleted without a decision. Obsolete text on a card is cleaned up; the card itself stays until the owner archives it.
- Failures are retried a limited number of times, then handed back to the orchestrator, then to the owner.

## 7. Integrations

| Channel | Role |
|---|---|
| WhatsApp (WAHA) | Site and logistics chat; read by the orchestrator; send only after the gate |
| Gmail / Google Drive | Mail and file store; attachments are downloaded and parsed |
| Trello | Shared procurement board and its written protocol |
| Owner's Windows PC | Read-only source for drawings, 1C exports, and the archive |
| Scenario dispatcher | Starts the daily review and the catch-up run |

There is no automatic posting to public social networks except through Insta Bot, and only after the owner approves the exact post.
