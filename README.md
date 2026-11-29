# twitter-automation X News Poster: AI News Automation

An n8n workflow that collects AI/ML news, ranks recent stories, drafts concise posts with OpenAI GPT-4o-mini, and publishes them to X through API v2.

> **Status: workflow prototype with production-oriented documentation.** Live execution, credentials and publishing have **not** been verified. Every diagram below describes the exported workflow configuration, not verified runtime behavior.

## Contents

1. [System architecture](#system-architecture)
2. [Layer-by-layer behavior](#layer-by-layer-behavior)
3. [Publish and retry flow](#publish-and-retry-flow)
4. [Known wiring gaps](#known-wiring-gaps)
5. [Workflow variants](#workflow-variants)
6. [Production target (not implemented)](#production-target-not-implemented)
7. [Repository structure](#repository-structure)
8. [Getting started](#getting-started)
9. [Verification checklist](#verification-checklist)
10. [References](#references)

## System architecture

The workflow runs as seven layers. Open [architecture.html](./architecture.html) locally for the standalone, responsive version of this diagram (light/dark mode and print support). GitHub's file viewer may show the HTML source instead of rendering it, which is why the same diagram is kept here in Mermaid.

```mermaid
flowchart TD
    subgraph L1["1 · Scheduling"]
        S["Schedule Trigger<br/>every 4 hours"]
    end

    subgraph L2["2 · Acquisition"]
        HN1["Hacker News Algolia<br/>AI/ML"]
        HN2["Hacker News Algolia<br/>transformer models"]
        HN3["Hacker News Algolia<br/>AI models"]
        SG["Serper: Google News<br/>full variant only"]
    end

    subgraph L3["3 · Processing · JavaScript Code node"]
        R["Merge and Rank News<br/>normalize, dedupe by link and title,<br/>rank by date, keep up to 8"]
    end

    subgraph L4["4 · Enrichment · full variant only"]
        C["Fetch Context<br/>Serper search for context and caveats"]
    end

    subgraph L5["5 · Generation"]
        A["AI Write Tweet<br/>OpenAI gpt-4o-mini<br/>prompt targets under 260 characters"]
    end

    subgraph L6["6 · Formatting and publication"]
        P["Prepare Tweet<br/>extract text, clean, truncate to 280,<br/>attach source metadata"]
        X["Post to X<br/>POST /2/tweets"]
    end

    subgraph L7["7 · Outcome"]
        E{"Has errors?"}
        W["Wait 5 minutes"]
        N["Log Result<br/>no-op, terminal"]
    end

    S --> HN1
    S -. "not wired in exports" .-> HN2
    S -. "not wired in exports" .-> HN3
    S -. "not wired in exports" .-> SG

    HN1 --> R
    HN2 --> R
    HN3 --> R
    SG --> R

    R --> C
    R -. "HN-only variant skips enrichment" .-> A
    C --> A
    A --> P
    P --> X
    X --> E
    E -- "Yes" --> W
    W -- "retry" --> X
    E -- "No" --> N

    classDef trig fill:#ece6ff,stroke:#7c5ce6,color:#1f2328
    classDef src fill:#dbeafe,stroke:#1f6feb,color:#1f2328
    classDef proc fill:#d5f5ef,stroke:#0f9488,color:#1f2328
    classDef ai fill:#fdecc8,stroke:#b86e00,color:#1f2328
    classDef pub fill:#e6ebf2,stroke:#5b6b82,color:#1f2328
    classDef ok fill:#d7f3de,stroke:#1a7f37,color:#1f2328
    classDef err fill:#ffdfe0,stroke:#cf222e,color:#1f2328
    class S trig
    class HN1,HN2,HN3,SG src
    class R,P proc
    class C,A ai
    class X,E pub
    class N ok
    class W err
```

**How to read it:** solid arrows are declared connections. Dashed arrows are either missing trigger wiring or the alternative (HN-only) path. Google News and context retrieval exist only in the full variant.

## Layer-by-layer behavior

| # | Layer | Implementation | What it does |
| --- | --- | --- | --- |
| 1 | Scheduling | n8n Schedule Trigger | Runs every four hours once the workflow is activated |
| 2 | Acquisition | Hacker News Algolia API; Serper API | Retrieves AI/ML, transformer and model news (three Hacker News searches; Google News through Serper in the full variant) |
| 3 | Processing | n8n JavaScript Code node | Normalizes records, deduplicates by link and title **within the current input**, ranks by date and keeps up to eight |
| 4 | Enrichment | Serper HTTP request (full variant) | Searches for technical context and caveats about the selected stories |
| 5 | Generation | OpenAI Chat Completions, `gpt-4o-mini` | Drafts a source-linked post; the prompt targets under 260 characters |
| 6 | Formatting and publication | n8n JavaScript Code node; n8n X node | Extracts the generated text, cleans it, truncates to 280 JavaScript characters and attaches source metadata, then submits the post to X API v2 |
| 7 | Outcome | IF, Wait and No Operation nodes | Checks the response for errors, waits five minutes and loops back to publishing, or ends at a terminal no-op |

## Publish and retry flow

The outcome layer loops back to the publishing node after every error response.

```mermaid
sequenceDiagram
    participant WF as n8n workflow
    participant X as X API v2

    WF->>X: POST /2/tweets (user-context credentials)
    alt response has errors
        X-->>WF: error response
        WF->>WF: Wait 5 minutes
        WF->>X: POST /2/tweets again
        Note over WF,X: The exported loop documents no retry limit,<br/>backoff, rate-limit handling or duplicate check
    else no errors
        X-->>WF: response
        WF->>WF: Log Result (no-op)
    end
```

Because the workflow stores no publishing state, an ambiguous response (for example a timeout after X accepted the post) can lead to a repeated post. This is tracked as the P0 idempotency and retry controls under [Production target](#production-target-not-implemented).

## Known wiring gaps

These are properties of the exported workflows. Resolve them before relying on all-source aggregation.

| Gap | Effect | Required fix |
| --- | --- | --- |
| Only the AI/ML Hacker News fetch is connected to the Schedule Trigger in either export | The transformer-model, AI-model and Serper fetches do not run on schedule | Connect every fetch node to the trigger |
| No coordinated fan-in before the merge step | All-source aggregation is not reliable even after the trigger is wired | Add an explicit merge so the ranking step runs once per batch with all sources |
| Full workflow's enrichment response needs item mapping review | Original story title and link may not survive the context lookup | Map title and link through the enrichment step |
| Deduplication works only within the current input | The same story can be posted again on a later run | Persist story fingerprints across executions |
| `api_keys.env` is a tracked file | Possible secret exposure | See [Security](#security) |

## Workflow variants

```mermaid
flowchart LR
    subgraph FULL["x-news-poster.json · full workflow"]
        direction LR
        F1["3 Hacker News searches"] --> F3["Merge and rank"]
        F2["Serper Google News"] --> F3
        F3 --> F4["Serper context"] --> F5["GPT-4o-mini"] --> F6["Prepare and post to X"]
    end
    subgraph HN["x-news-poster-hn-only.json · reduced workflow"]
        direction LR
        H1["3 Hacker News searches"] --> H3["Merge and rank"] --> H5["GPT-4o-mini"] --> H6["Prepare and post to X"]
    end
```

| Feature | Full workflow | HN-only workflow |
| --- | --- | --- |
| Hacker News searches | 3 configured | 3 configured |
| Serper news and context | Configured | Not used |
| OpenAI / X | Required | Required |
| Schedule | Every 4 hours | Every 4 hours |

## Production target (not implemented)

The controls below are recommendations, not claims of implementation. The target adds explicit fan-in, persistent state, validation, a review queue and bounded retries.

```mermaid
flowchart TD
    subgraph T1["Ingest"]
        S["Scheduler"] --> F["Parallel fetch and explicit merge"]
        F --> N["Normalize and validate"]
    end
    subgraph T2["Select"]
        D["Persistent deduplication"]
        R["Rank and enrich"]
    end
    subgraph T3["Generate and validate"]
        A["LLM generation"]
        V{"Content and source validation"}
    end
    subgraph T4["Deliver"]
        O["Durable outbox"]
        X["X API"]
        T{"Outcome"}
        B["Bounded backoff"]
    end
    subgraph T5["Record"]
        P["Persist post ID"]
        Q["Review queue"]
        M["Metrics and audit logs"]
    end
    DB[("Persistent state")]

    N --> D --> R --> A --> V
    V -- "Reject" --> Q
    V -- "Pass" --> O
    O --> X --> T
    T -- "Confirmed success" --> P
    T -- "Transient failure" --> B --> O
    T -- "Permanent or ambiguous" --> Q
    P --> M
    Q --> M
    D --- DB
    O --- DB
    P --- DB
```

| Priority | Control | Acceptance criterion |
| --- | --- | --- |
| P0 | Secrets | No real keys in tracked files; rotate any exposed credentials |
| P0 | Fan-in and context mapping | All enabled sources run; original title and link survive enrichment |
| P0 | Publish validation | Reject empty text, preserve the source URL, enforce X weighted length |
| P0 | Idempotency | Persist story fingerprint, publishing state and returned post ID; reconcile ambiguous responses before retry |
| P0 | Retry policy | Bounded retries for transient failures; honor rate-limit headers; stop on permanent auth or validation errors |
| P1 | Observability | Structured logs, execution IDs, error alerts and publication metrics with secret redaction |
| P1 | Editorial safety | Treat external news as untrusted input; validate claims and links; review uncertain content |
| P1 | Tests | Mock API success, empty input, malformed dates, duplicate stories, 429, 5xx and network timeouts |

## Repository structure

```text
.
├── README.md                         # This documentation
├── architecture.html                 # Standalone layered diagram
└── twitter-automation/
    ├── package.json
    └── n8n/
        ├── README.md
        ├── api_keys.env               # Existing tracked file; review for secrets
        ├── x-news-poster.json         # Full workflow
        └── x-news-poster-hn-only.json # Reduced workflow
```

## Getting started

1. Run an n8n instance and open its workflow editor.
2. Import the desired JSON workflow from `twitter-automation/n8n/`.
3. Configure OpenAI HTTP Header Auth (`Authorization: Bearer <key>`), Serper Header Auth (`X-API-KEY`, full workflow only) and X user-context credentials authorized to publish posts.
4. Review node wiring and item mappings, including the full workflow's enrichment response, and fix the [known wiring gaps](#known-wiring-gaps). Verify credential selection and API access in your environment.
5. Disable or disconnect the publishing node while manually testing retrieval, ranking, generation and formatting.
6. Enable publishing only after validation, then activate the schedule. Confirm the instance timezone and execution retention settings.

### Security

Never commit real credentials. If the existing `api_keys.env` contains real secrets, revoke and rotate them, remove them from tracking and review Git history. Store secrets in n8n credentials or a managed secret store. No credential values are included here.

## Verification checklist

- [ ] Workflow imports and credentials resolve.
- [ ] Each enabled source returns records and fan-in runs once per batch.
- [ ] Deduplication works across scheduled executions.
- [ ] Generated post is nonempty, source-linked and within X weighted limits.
- [ ] A successful publish returns and persists a post ID.
- [ ] Retry limits and ambiguous-response reconciliation prevent repeated posts.
- [ ] Logs and alerts are usable without leaking credentials.

## References

- [n8n documentation](https://docs.n8n.io/)
- [Hacker News Algolia API](https://hn.algolia.com/api)
- [Serper](https://serper.dev/)
- [OpenAI API](https://platform.openai.com/docs/)
- [X API](https://docs.x.com/)

Source: workflow definitions in the repository's `main` branch, commit `d58df8c`. Production controls above are recommendations, not claims of implementation. No license file was identified in the inspected tree; confirm licensing before redistribution.
