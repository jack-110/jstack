# {Process name}

> Copy this file into the part directory, for example `wiki/agreement/`. Delete this note.
>
> One file is one business process, in one part. For a process in another part, write one line and a link.
> Business first, then technical. A non-technical reader must understand sections 1 to 3.
> Diagrams first, text second. No paragraphs. One line per item. About 5 items per section.
> Keep service, API, table, and field names as written in code.
> Mark anything without a source as unconfirmed. Do not invent steps, time limits, or statuses.
> Link to sibling files and external vendor files instead of repeating them.

- Part: `{part}`
- Status: draft
- Verified by: {code, documents, and owner input used. Say what was not confirmed}
- Last checked: unconfirmed
- Read first: [overview]({link})

## 1. Purpose

{Two lines: what the process does and why. Then one line for scope and links to neighbouring processes.}

## 2. Business flow

One swimlane diagram, one lane per actor. About 5 to 10 boxes. Another part or a vendor is one lane with a link.

```mermaid
flowchart TD
  subgraph A["{actor 1}"]
    a1["{step}"]
  end
  subgraph B["{actor 2}"]
    b1["{step}"]
  end
  a1 --> b1
```

1. {Numbered steps, one line each. Say what the user or business sees.}
2. {What happens when it fails, in one line, with a link to issue handling.}

## 3. Who calls

Calls in order, one row per call. `Caller` is who makes the call. `API` is the callee, written as `{service} {API} {caller or params that tell flows apart}`.

- `{service}`: the service that owns the API, for example avalon, dough, trading, IRIS.
- `{API}`: `METHOD /path` as in code. For a Feign client or interface, put its name first.
- `({differentiator})`: only when the same API serves several flows, for example `channel`, `transferType`, a header, or a caller name. Omit otherwise.

| Step | Caller | API |
| --- | --- | --- |
| {step} | {caller} | {service} `{METHOD /path}` ({caller or params that differentiate the flow}) |

## 4. Technical

### Sequence

Mark the step that writes state. Name a database participant `{name} db`, for example `dough_business db`.

```mermaid
sequenceDiagram
  participant C as {caller}
  participant S as {service}
  participant DB as {name} db
  C->>S: {request}
  S->>DB: {write state}
```

### API

One table per API. Required is `✅` or `-`. Nested fields as rows under the parent.

***Method: POST, url: `{real URL}`***

| Field Name | Type | Required | Description |
| --- | --- | --- | --- |
|  |  |  |  |
| Response | | | |
|  |  |  |  |

### MQ

| Name | Role |
| --- | --- |
|  |  |

### Database

Tables this process reads or writes. Name the service that owns each table. Omit tables that are not used. Do not dump the full schema — only columns and values this process sets or depends on. Link to the part overview for shared catalogs.

| Table | Service | Flow | Read / write |
| --- | --- | --- | --- |
|  |  |  |  |

Under the table, one short subsection per important table: key columns and the values this process stores (status literals, caller, vendor, IDs).

### Rules and checks

| Rule | Detail |
| --- | --- |
|  |  |

### Failure and retry

One small diagram per scenario.

```mermaid
flowchart LR
  f["{failure}"] --> r["{retry or stop}"]
```

Symptoms and actions live in [issue handling]({link}), not here.

## 5. Unconfirmed

- {Open question. Name the owner and a recommended default when you know them.}
