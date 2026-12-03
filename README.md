# Swamy's FENXT office hours

> Knowledge-sharing sessions for the FENXT BB India team: notes, discussion questions, answers, and follow-ups.

<!-- markdownlint-disable-next-line MD013 -->
![Audience: FENXT BB India](https://img.shields.io/badge/Audience-FENXT%20BB%20India-4F86A6?style=flat-square) ![Markdown content](https://img.shields.io/badge/Content-Markdown-568F80?style=flat-square&logo=markdown&logoColor=white) ![Sessions: 1 prepared](https://img.shields.io/badge/Sessions-1%20prepared-6F79A8?style=flat-square) ![Q&A log: awaiting first session](https://img.shields.io/badge/Q%26A%20Log-Awaiting%20first%20session-9B739A?style=flat-square) ![Theory and discussion](https://img.shields.io/badge/Format-Theory%20%2B%20Discussion-B18455?style=flat-square) ![Latest topic: Understanding LLMs](https://img.shields.io/badge/Latest%20Topic-Understanding%20LLMs-A66F72?style=flat-square) ![Markdown lint](https://img.shields.io/badge/Checks-markdownlint-758493?style=flat-square)

[Sessions](#sessions) · [Ask a question](#ask-a-question) · [How it works](#how-it-works) · [Layout](#layout) · [Maintaining this repo](#maintaining-this-repo) · [Progress](#progress) · [Ground rules](#ground-rules)

## What this is

A place where I share what I learn with the FENXT BB India team. Each session keeps:

- **Session notes**: the agenda, the explanation, and the discussion questions.
- **Q&A log**: the questions you asked, the answers we reached, and any follow-ups.

Read a session's notes before it to get the most from the discussion, or afterwards to catch up.

## Sessions

| Date | Topic | Format | Notes |
| --- | --- | --- | --- |
| 4 December 2026 | Understanding large language models | Theory and discussion, 30 minutes | [notes](sessions/2026-12-04-understanding-llms/notes.md) |

## Ask a question

Bring your question to the next session, or send it to Swamy beforehand. Questions are recorded without names unless you ask to be named.
Good questions often become a follow-up session.

## How it works

```mermaid
flowchart LR
    question["Question or topic"] --> session["Office-hours session"]
    session --> notes["Session notes"]
    session --> qa["Q&A log"]
    qa --> followup["Follow-up: next session or exercise"]

    classDef inputRole fill:#5B9BD5,stroke:#2E4E6A,stroke-width:2px,color:#000000
    classDef activityRole fill:#E0A458,stroke:#70522C,stroke-width:2px,color:#000000
    classDef outputRole fill:#6BB38A,stroke:#365A45,stroke-width:2px,color:#000000
    classDef nextRole fill:#9C7BC9,stroke:#4E3E64,stroke-width:2px,color:#000000
    class question inputRole
    class session activityRole
    class notes,qa outputRole
    class followup nextRole
```

```text
Question or topic --> Office-hours session --+--> Session notes
                                             |
                                             +--> Q&A log --> Follow-up: next session or exercise
```

## Layout

See the [folder structure guide](docs/01-folder-structure.md).

```text
sessions/
  <yyyy-mm-dd>-<topic>/
    notes.md      agenda, explanation, discussion questions, Q&A, follow-ups
    src/          only when the session has runnable demo code
```

## Maintaining this repo

There is no code yet, so there are no build, run, or test commands. With Node.js 22+ installed, check Markdown from the repo root before committing:

```powershell
npx --yes markdownlint-cli2@0.23.3
```

Swamy brings the topic for each session and agrees its scope before any material is added.
For AI-assisted preparation, use the [Claude guide](docs/prompts/01_claude_workflow.md) or [GHCP guide](docs/prompts/02_ghcp_workflow.md): five selectable stages (agree, assess, complete, verify, hand off), also available as `/repo-workflow` through the shared [repo-workflow skill](.claude/skills/repo-workflow/SKILL.md).
Supporting files: [conventions](CONVENTIONS.md), [corrections](CORRECTIONS.md), [editing coordination](SESSION_STATE.md), [handoff index](HANDOFF.md), and [knowledge index](MEMORY.md).

## Progress

- Prepared: [4 December 2026 - Understanding LLMs](sessions/2026-12-04-understanding-llms/notes.md).
- Next: record anonymized questions and any agreed follow-ups after the discussion.

## Ground rules

- This repo is for Blackbaud colleagues. Do not copy its notes outside the company.
- Record questions without attendee names unless they agree to be named.
- No secrets, credentials, or customer data in notes or demos.
- Demo code follows the shared rules in `AGENTS.md`, including test-first for any code.
- Follow-ups that become exercises go to the matching learning repo, not here.

## Related repos

These are Swamy's private learning repos; ask Swamy if you would like access.

| Repo | Role |
| --- | --- |
| [architecture-learning-hub](https://github.com/Blackbaud-ViswanathaSwamyPK/architecture-learning-hub) | Index of Swamy's architecture-learning repos |
| [tdd-in-practice](https://github.com/Blackbaud-ViswanathaSwamyPK/tdd-in-practice) | Test-driven development katas that follow-ups can become |
| [clean-code-in-practice](https://github.com/Blackbaud-ViswanathaSwamyPK/clean-code-in-practice) | Clean code exercises that follow-ups can become |
| [engineering-governance](https://github.com/Blackbaud-ViswanathaSwamyPK/engineering-governance) | Shared AI-assisted engineering standards |
