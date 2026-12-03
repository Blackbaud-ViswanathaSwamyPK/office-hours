# GHCP prompts for swamy-fenxt-office-hours

## Usage

Five prompts, one per stage of the shared workflow: **1 Agree**, **2 Assess**, **3 Complete**, **4 Verify** and **5 Hand off**. Run one stage at a time, in order. Each stage stops and waits for you.

Use them in GitHub Copilot (Chat in VS Code, or the CLI). Every prompt names swamy-fenxt-office-hours, so they work from the multi-root workspace; the active editor or an attachment does not choose the repo.

- **Not sure where you are?** Paste this as written:

  > Start repo-workflow in swamy-fenxt-office-hours. Resolve that workspace folder and its Git root, not the active editor. Run start-work, report the branch and state, show me the five stages, and wait for my choice.

- **Know the stage?** Copy its block, replace each `<...>` field, and paste that block alone. If `/repo-workflow` appears in a fresh Copilot session's skill list, you can use it with the stage number and the same fields instead.

Every block runs under the [repo-workflow skill](../../.claude/skills/repo-workflow/SKILL.md), which holds the shared rules: start-work first, one stage only, stop at the stage's end, evidence for every claim, nothing committed. The blocks add only what is specific to this repo: it holds the office-hours sessions in `sessions/<yyyy-mm-dd>-<topic>/notes.md`; the notes are shared with the FENXT BB India team, so they never record attendee names, secrets or customer data.

Reading or editing this guide does not run anything. The [Claude guide](01_claude_workflow.md) has the same five blocks.

## 1. Agree the concept

```text
Use repo-workflow stage 1 (Agree) in swamy-fenxt-office-hours.
Its contract is in .claude/skills/repo-workflow/SKILL.md.

Concept: <a session topic or question, e.g. "how to choose between a queue
and a direct call">

Goal: agree the session before any material is written.

1. Agree the audience's needs (without naming anyone), the scope and the
   expected outcome.
2. If material will be created, agree the session date and slug.
3. Agree whether the demo needs runnable code. Agree a stack and a testable
   behaviour only for a demo I ask for.

Stop when I agree. Do not create a session folder or invent questions or
answers.
```

## 2. Assess gaps

```text
Use repo-workflow stage 2 (Assess) in swamy-fenxt-office-hours.
Its contract is in .claude/skills/repo-workflow/SKILL.md.

Scope: <the agreed topic, or existing session notes or material>

Goal: find the gaps in the material, with evidence.

1. Check the agenda, the questions, the evidence behind each answer, and the
   open follow-ups.
2. Keep verified answers apart from assumptions. Inspect demo behaviour and
   tests only if a demo exists.
3. Find any private data that must not reach the shared notes, without
   repeating it in the findings.
4. Use anonymised questions and original examples.
5. Propose one bounded update to the material.

Stop for my approval. Do not grow it into a course or an exercise.
```

## 3. Complete the approved step

```text
Use repo-workflow stage 3 (Complete) in swamy-fenxt-office-hours.
Its contract is in .claude/skills/repo-workflow/SKILL.md.

Approved step: <the session date and slug, the material and its exact scope>
Acceptance: <the learning outcome or demo behaviour to observe>

Goal: prepare the approved material, and only that.

1. Keep the agenda, questions, answers and follow-ups in
   sessions/<yyyy-mm-dd>-<topic>/notes.md. Add src/ only for an agreed
   runnable demo.
2. Keep unanswered questions visible, cite the facts you checked, and leave
   out personal data, credentials and customer information.
3. For a demo, see one test fail for the intended reason, then write the
   minimum behaviour to pass.
4. Propose exercise-sized follow-ups for another repo; do not build them
   here.

Do not invent attendance or answers. Do not commit.
```

## 4. Verify the result

```text
Use repo-workflow stage 4 (Verify) in swamy-fenxt-office-hours.
Its contract is in .claude/skills/repo-workflow/SKILL.md.

Material: <the approved session material or demo>
Acceptance: <the agreed outcome>

Goal: show whether the material is ready. Edit nothing.

Report each check as pass, fail, blocked or not applicable, with evidence:
1. Each question in scope has an evidence-backed answer or an open follow-up.
2. Links, original illustrations, and no private data.
3. npx --yes markdownlint-cli2@0.23.3 (Node.js 22+).
4. The demo's tests and build, only if the tooling exists and the demo
   changed.
5. Seven distinct badges in seven medium-tone colours per affected README,
   and diagrams with matching text versions.
Prepared material does not prove that a session happened or a demo ran.

Do not publish, schedule or create a follow-up session.
```

## 5. Hand off

```text
Use repo-workflow stage 5 (Hand off) in swamy-fenxt-office-hours.
Its contract is in .claude/skills/repo-workflow/SKILL.md.

Material: <the session preparation, finished or not>

Goal: leave a record the next session can resume from.

Use the handoff skill and record:
1. The topic, and the date and slug if agreed.
2. The material paths, the verified answers and the open questions.
3. The exact checks run, the next preparation step and any blocker.

Keep the Q&A in the session notes and link to it rather than copying it into
a plan. Do not name attendees, or turn a follow-up into unapproved work in
another repo. Keep the existing handoff index as links only.
```
