# The blueprint: a single-report AI organization

## The idea in one picture

```mermaid
flowchart LR
    S[Script<br/>fixed sources] --> M[(Shared memory<br/>one folder)]
    SC[Scout<br/>outside signals] --> M
    R[Researcher<br/>your requests] --> M
    B[Builder<br/>repeatable work] --> M
    A[Auditor<br/>checks + weekly report] -. reads .-> M
    A --> M
    M --> L[Lead<br/>reads everything]
    L --> D[3–5 decisions a day]
    D --> O((Owner))
    O -->|yes / no / done| M
```

Four parts:

1. **Org blueprint.** Seven roles, defined by job, not by model. See [`blueprint/roles/`](blueprint/roles/).
2. **Role skills.** Each role card says what it does, what it hands in, and what it must never do. Paste one into any agent and it knows its job.
3. **Shared memory.** One folder every agent reads and writes. See [`memory/`](memory/).
4. **Governance.** The rules that stop it from turning into chaos. See [`governance/`](governance/).

## Why one Lead

Every extra agent that talks to you adds a chat to read, a format to learn, and a thing to check on. One Lead reads everyone's work and gives you a short list. Your attention goes in one place.

## Why files, not chat

- **You see everything in one place.** Open the folder and you know what every agent did.
- **Agents can be swapped.** A new tool only needs to read and write the same files.
- **Nothing is lost when a chat ends.** Files stay.
- **Failures are visible.** An agent that can't finish writes an error card. You see it in the morning.

## Map it to your business

The roles stay the same. Only what they watch changes.

| Business | Scout watches | Researcher digs into | Lead decides with you | Owner does by hand |
|---|---|---|---|---|
| Content | Live discussion, news | Videos and articles on a topic | Which ideas to make today | Writes and posts |
| Sales | New leads, competitor moves | A target company before a call | Which leads to contact | Sends the messages, takes the calls |
| Support | New tickets and reviews | Past cases like this one | Which issues need a product fix | Replies to upset customers |
| Hiring | New applicants | A candidate's public work | Who gets an interview | Interviews and makes offers |

The worked example is the content case: [`cases/content-hub/`](cases/content-hub/).

## Start smaller than you think

You don't need seven agents. One chatbot can play every role, in order, once a day. The structure is what saves time, not the number of tools. See [`04_setup_checklist.md`](04_setup_checklist.md).
