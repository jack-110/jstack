---
name: scenario-doc
description: Create, revise, or review Midend wiki scenario pages using templates/scenario_v2.md. Simplify business and technical flows, document API and persistence behavior, trim failure and retry coverage, and keep scenario indexes and related pages consistent.
disable-model-invocation: true
---

# Scenario documentation

Read `templates/scenario_v2.md`, the target page, and its part index before editing in midend-wiki. Use `wiki/lending/loan-application/mab-gpl-loan-application.md` as a reference for a single entry flow and `wiki/agreement/mab-lba.md` for independently triggered business moments.

For a directory review, compare sibling pages for heading order, metadata, terminology, table headers, and diagram conventions. Preserve differences supported by the implementation. Check index labels and relative links against the current files and status metadata. When the user requests a proposal first, describe the proposed edits and wait before changing files.

Code is the source for behavior. A product note (Lark or otherwise) may supply product words for sections 1 and 2. When they disagree, follow the code and name the note that was not used.

## Page rules

- One file is one business outcome, in the part that owns that outcome: `wiki/agreement/`, `wiki/funding/`, `wiki/payment/`, or `wiki/lending/`. Duties are in `systems.md`. Repository paths are in `sources.md`.
- Another part or vendor is one handoff sentence and a link. Do not restate its classes, tables, or internal steps.
- A vendor file under `external/` exists only when that vendor has its own configuration, callbacks, or error codes.
- Symptoms, which table to query, and what to do belong in the part's `issue-handling` page. The process page links to it.
- Sections 1 to 3 use product words a non-technical reader can follow. Service, API, table, and field names stay as written in code, and they belong in sections 3 and 4. The entry API may appear once in Purpose.
- Do not invent steps, time limits, statuses, HTTP codes, or required flags. Anything without a repository, API, table, or runtime source goes in **Unconfirmed**.
- Volatile configuration and metric values are not copied. Point at `sources.md`. A number kept on the page needs the date it was checked.
- `promo`, `boss`, `invoice`, `data-service`, and projects with no part tag stay in `systems.md`. They do not get a `wiki/` directory.

## File setup

Skip this when the page already exists. Edit that page.

1. Copy `templates/scenario_v2.md` into the part directory. Name it `{product}-{process}.md`, lowercase and hyphenated.
2. Delete the instruction blockquote. Leave the metadata list and the five sections.
3. Set `Part` to the directory name and `Status` to `draft`.
4. Set `Verified by` to the classes and methods actually read, then `Owner review was not confirmed.` Set `Last checked` to the date the code was read (`YYYY-MM-DD`).
5. Point `Read first` at the part `README.md` or `overview.md`.
6. Add the file to the part README scenario list as `(draft)`, and add a row to the scenario table in `wiki/README.md` when this outcome is not listed yet.

Do not set `Status` to `reviewed` unless a named person has reviewed the page. Record that name in `Verified by`.

## What each section contains

Fill only the sections the user asked for. Leave the others as they are.

### 1. Purpose

One or two sentences.

1. What the process does and the outcome the business sees. The entry API may appear once.
2. Where this file stops, and a link to the next process. Omit this sentence when the first already says where it stops.

### 2. Business flow

Diagram first. Actors are business parties or the few services a reader already knows (`Biz End`, `trading`, `risk`, `loan-trade`). Not classes, and not every downstream service.

Draw the outcome path only. Skip parameter checks and other guards: a missing field, a product or amount check, a credit-account status check, a lock, and a repeat of the same request that returns the stored result. Those belong in **Rules and checks**.

Use a `sequenceDiagram` when parties answer each other, as on the GPL and LBA pages. Use a `flowchart` when the page is a decision with no reply. About 5 to 10 boxes. `alt` / `else` only for outcomes the business sees, such as approved, rejected, returned, or canceled. Not for a failed check.

Then about 5 numbered lines: what the user or the business sees, in order. The last line is what happens on failure, with a link to issue handling when that page exists.

### 3. Who calls

One row. This section records who triggers the scenario: the first API that starts it. Later calls in the same run stay on the technical sequence.

| Step | Caller | API |
| --- | --- | --- |
| {step} | {who starts the scenario} | {service} `{METHOD /path}` |

- `Step` names the business moment that starts the process, such as Reserve.
- `Caller` is the party that sends that first call. When a search of client interfaces and the route string finds no in-repo caller, write `no in-repo caller found` in one line under the table.
- `API` is the callee: service name, then `METHOD /path` as in code. Append a differentiator in parentheses only when the same API serves more than one flow (`channel`, `transferType`, a header, or a caller name).
- When a message or a job starts the scenario, that row is the exchange or the job, and `Caller` is who publishes or schedules it.
- When the page covers several moments that each start on their own, as on the LBA page, one row per moment that a caller starts. A hop inside one of those moments is still a sequence arrow.

### 4. Technical

#### Sequence

One participant per Spring application or deployable service, plus a broker when a message is published. Not classes, controllers, mappers, or repositories.

Keep the main chart readable from entry to result. For a flow that uses an existing pre-run, show where the application consumes its result and how that affects the next call or outcome. Link to the separate process for pre-run creation and its internal states. For a diagram-only edit, preserve the surrounding technical prose and tables.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Biz End
    participant Trading as trading
    participant Loan as loan-trade
    Client->>Trading: POST /batch/loan-orders
    Trading->>Trading: loan order query
    alt no loan order
        Trading->>Trading: loan order creation
    end
    Trading->>Loan: POST /loan/create-loan-batch
    Loan-->>Trading: loans created
    Trading-->>Client: HTTP 200
```

- The first arrow is the entry `METHOD /path`.
- Every hop that leaves a service is a real `METHOD /path` or an exchange name.
- A local read or write that chooses the next call is a self-message on that service. Do not use `Note over`.
- Use `alt` for branches that materially change the downstream route, persisted outcome, or caller response. Summarize routine guards in **Rules and checks**. Show a failed check in the sequence when the resulting response is needed to understand the flow.
- Combine consecutive internal operations into one descriptive self-message when their order is incidental. Move service internals to a focused sub-chart only when a reader needs them to understand a distinct outcome. Start that chart at the service API and label any database arrows with the table name.
- Do not use Mermaid `box` or color.

This overrides the class-level participants in the sequence-flow skill. Recover the call chain the same way, then draw services.

#### API

One request table and one response table for each API that a caller outside the implementing service uses to run this process. Downstream APIs stay on the sequence. They do not get field tables.

```markdown
***Method: POST, url:*** `/batch/loan-orders`

Request
| Field Name | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionInfo` | List | ✅ | One object per merchant item |
| `transactionInfo.transactionId` | String | ✅ | Idempotency key, with `userId` |

Response
| Field Name | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | enum | | `WAITING_CONFIRM`, `REJECTED`, or `RETURNED` |
```

- Nested fields are `parent.child` rows.
- Required is `✅` only when the code rejects a missing value. Otherwise `-`.
- Types are the DTO types (`String`, `BigDecimal`, `enum`, `List`, `Map`, `Object`, `Date`).
- When a real request or response body for this product is available, the table follows that body. Omit a field the body does not contain.
- Keep a field the body omits only when this process branches on it and the body is one case of that branch, such as a promotion block on a purchase that has none.
- A nested map such as `extraInfo` or `userInfo` is one row. Do not add its children.
- One sentence above the request table names the body the rows follow and any field kept beyond it.
- After the tables, one line for the HTTP result: which outcomes are 200, which are 500, and which exception type is unmapped. An unmapped type is unconfirmed, not 500 by assumption.

#### MQ

| Name | Role |
| --- | --- |
| `{exchange}` | Fanout or direct. When it is published, the routing key, the body fields, and what a send error does |

#### Database

Required on every process page. Only tables this process reads or writes. Omit the rest.

| Table | Service | Flow | Read / write |
| --- | --- | --- | --- |
| `loan_order` | trading | Apply | Read, write |

Use short bullets above or below the table for explanations, such as when a repeated `transactionId` causes the stored order to be read.

Then one `erDiagram` of every table in that list. Each physical table is its own entity, with no column list inside the entity. The relationship label is the join column (`loan_order_id`, `business_id`). Do not merge several tables into one box.

Explain join conditions that the diagram label cannot carry in bullets below the diagram, such as a composite key or a suffix on `business_id`.

Then one short subsection per table whose columns this process sets or branches on. The column table under the diagram lists those columns only, not the schema. When the column stores an enum int, write the name and the int: `WAITING_CONFIRM` (4). Link the part overview for a shared catalog.

#### Rules and checks

One row per guard that stops the call, returns a stored result, or changes the outcome. Name the idempotency key and the lock as the code defines them.

#### Failure and retry

Keep cases that change the caller's retry decision, leave durable partial state, or require recovery or reconciliation. Cover routine validation, unchanged rejections, and ordinary idempotent replays in **Rules and checks** unless they affect recovery. Combine failures with the same caller result and recovery behavior.

| Failure | Caller result | Retry or recovery |
| --- | --- | --- |
| {failure point} | {verified response or error code} | {verified retry behavior or recovery path} |

Keep table cells short. Use bullets above or below the table for details such as what has already been persisted, which idempotency key to reuse, and which state a retry finds. Link to issue handling for operational steps. Add a diagram only when recovery branches or timing are easier to understand visually.

### 5. Unconfirmed

One bullet per gap. Name the missing source. Name the owner and a recommended default when those are known.

## Evidence

- Find the entry with the route, listener, or job the user named. Trace it through the services that change the outcome. Use the codebase-memory graph when the repo is indexed; use search for route strings, SQL, annotations, and enum constants.
- Read the controller, the service method, the enum, the mapper, and the exception handler before writing a status, a required flag, an HTTP code, or a column value.
- State a missing caller as "no in-repo caller found" after searching client interfaces and the route string. Do not write "there is no caller."
- A product page with a matching title can be a different document. Record which page was used and which page was skipped.

## Mermaid

Parse every fence before finishing. Fix the diagram until it parses. Labels with parentheses, commas, or slashes stay inside quotes. `alt` / `else` / `end` and `opt` / `end` stay balanced.

## Checklist

- The instruction blockquote is gone.
- Sections 1 and 2 contain no class names.
- Section 2 is the outcome path. Parameter checks are in Rules and checks, not in the diagram.
- Section 3 is the call that starts the scenario. Later calls stay on the sequence. API tables omit in-service calls.
- The sequence uses one participant per service, `autonumber`, and real paths. Its branches explain consequential differences in behavior.
- Database and failure tables use short cells with explanatory bullets nearby. Each failure case has a distinct retry or recovery consequence.
- API tables follow a real body when one exists. `extraInfo` and `userInfo` are one row each.
- The database section has one ER diagram, one entity per table, and column tables of the columns this scenario sets or branches on.
- Every status, path, table, column, and required flag was read in code.
- Gaps are in **Unconfirmed**, with a default where one is known.
- A new page is listed on the part README and, when it is a new scenario, on `wiki/README.md`.
