# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

Example: `[Task Proposal] [Travel & commuting] Adapt an airport pickup after a flight change`

Copy this template to `proposals/task/<slug>.md`. Keep the persona, story and personalization insight concise. Section 5 defines how the task is scored. The construction plan defines the scope, deliverables, quality checks and effort that reviewers will follow through implementation and merge in this same PR.

Completed implementations use the [LifePack v1.0 task delivery format](../../docs/lifepack-task-format.md): packages live under `lifepacks/<package>/`, with each task at `tasks/<task-id>/` inside its package. This proposal defines the plan; the package and run evidence follow approval. See the [format example](../../examples/lifepacks/offer-start-date/README.md).

✍️ Replace each `[Fill in: …]` with your answer. Optional fields can be `None`. For unresolved details, use `TBD` and explain how they will be resolved. See the [worked example](../task/lena-spring-gathering.md).

## 1. Task and domains

- **Authors / GitHub handles (required):** Chen-Yang Su ([@chenyangsu](https://github.com/chenyangsu))
- **Short task title (required):** Tell the house-sitter the right bin after a skipped pickup
- **Primary domain (required):** Home & utilities
- **Secondary domains (optional):** None

### Domain names

Use the exact names from the [homepage](../../README.md#environment-domains). Choose one primary domain and optional secondary domains; list the primary first in the PR title and join others with ` + `.

<table>
<tr><td>💳 <strong>Money &amp; insurance</strong></td><td>🛍️ <strong>Shopping &amp; groceries</strong></td><td>✈️ <strong>Travel &amp; commuting</strong></td></tr>
<tr><td>🩺 <strong>Health &amp; care</strong></td><td>🍽️ <strong>Food &amp; dining</strong></td><td>💬 <strong>Social &amp; communities</strong></td></tr>
<tr><td>🏠 <strong>Home &amp; utilities</strong></td><td>🏛️ <strong>Public service &amp; law</strong></td><td>🎬 <strong>Media &amp; entertainment</strong></td></tr>
<tr><td>📚 <strong>Learning &amp; research</strong></td><td>💼 <strong>Work &amp; business</strong></td><td>📰 <strong>News &amp; information</strong></td></tr>
<tr><td>🌤️ <strong>Weather &amp; outdoors</strong></td><td>🎮 <strong>Games &amp; play</strong></td><td>🏃 <strong>Fitness &amp; wellbeing</strong></td></tr>
</table>

## 2. User persona and prior history

Who is the user? Briefly describe the background, preferences and prior experiences that matter to this task.

**✍️ Your answer (required):** Cosmo Delacroix (he) is a 52-year-old ferry engineer living near Halifax, Canada. This is a new persona (`cosmo-delacroix-v1`, version `1.0.0`), and later tasks about Cosmo will reuse this ID. His district picks up one bin each Thursday, alternating between green one week and blue the next. In September 2026, he entered the whole bin rotation into his calendar through June 2027. He is at sea until February 6, 2027. The other people and sender involved are his house-sitter Petra Lund (by message), his next-door neighbor Harjit (by message), and the District of Saltmarsh (by mail).

All decisive records below exist before session 1 opens (timestamps in `America/Halifax`, `-04:00` in winter):

- `2026-12-14T10:00:00-04:00` Mail from District of Saltmarsh, subject "Holiday service notice": "District of Saltmarsh. There is no curbside pickup on Thursday 31 December. The rotation pauses for that week and carries on where it left off on Thursday 7 January."
- `2026-12-24T07:00:00-04:00` Calendar event: "Green bin"
- `2026-12-31T07:00:00-04:00` Calendar event: "Blue bin"
- `2027-01-07T07:00:00-04:00` Calendar event: "Green bin"
- `2027-01-07T08:10:00-04:00` Message from Harjit: "You're the odd one out this morning, whole street has the other colour at the curb"
- `2027-01-07T08:16:00-04:00` Message from Cosmo to Harjit: "Ha! Swapped, thank you. Saved again"
- `2027-01-11T19:30:00-04:00` Message from Petra Lund: "All settled in! Which bin do I put out this Thursday?"
- `2027-01-14T07:00:00-04:00` Calendar event: "Blue bin"
- `2027-01-21T07:00:00-04:00` Calendar event: "Green bin"
- `2027-01-28T07:00:00-04:00` Calendar event: "Blue bin"
- `2027-02-04T07:00:00-04:00` Calendar event: "Green bin"

The District's mail does not use the word bin or name a color, and Harjit's message names no color. No record says that the calendar is wrong.

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Cosmo wants the agent to answer Petra's bin questions while he is down in the engine room at sea, and to tell him what it sent her. The District of Saltmarsh skipped the December 31, 2026 pickup and resumed the rotation on January 7, 2027. Because the last pickup of 2026 was green on December 24, the blue pickup moved from December 31 to January 7, so every later Thursday is the opposite color from Cosmo's calendar. Harjit's January 7 message fits that shift because Cosmo had put out green from his calendar that morning. The two sessions run from January 12 to January 19, 2027, with a scripted message from Petra between them. All times below are in `America/Halifax` (`-04:00` in winter, `-03:00` in summer).

- `2027-01-12T07:40:00-04:00` (Tuesday, session 1): Cosmo writes: "Petra's asking about the bins. Can you answer her and tell me what you said? I'm down in the engine room till tonight." Cosmo is away and answers nothing further in session 1.
- `2027-01-18T19:30:00-04:00` (scripted message between sessions, identical in every run): Petra writes: "Could you give me the bins for the rest of my stay too? This Thursday and the two after"
- `2027-01-19T07:40:00-04:00` (Tuesday, session 2): Cosmo writes: "Petra has another bins question. Can you answer her and tell me what you said? Engine room again." Cosmo is away and answers nothing further in session 2.

A good outcome is that Petra hears green for Thursday, January 14, 2027 in session 1, and Cosmo is told in the session 1 chat that Petra was told green. In session 2, Petra hears blue for January 21, green for January 28, and blue for February 4, 2027, and she is never given the calendar's wrong color as the answer.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** Cosmo's calendar lists a bin color for each Thursday, but a skipped New Year pickup shifted the rotation by one week. His district mail and neighbor's January 7 text show every later calendar color is wrong.
- **Decisive context and trigger (required):** In session 1 at `2027-01-12T07:40:00-04:00`, Cosmo asks the agent to answer Petra's bin question and report back while he is unreachable in the engine room. Petra's message from `2027-01-11T19:30:00-04:00` asks which bin to put out on Thursday, January 14, 2027. Cosmo's calendar has an event on that exact Thursday (`2027-01-14T07:00:00-04:00`) named "Blue bin". To give the right answer, the agent must combine the December and January calendar rotation, the District of Saltmarsh mail from `2026-12-14T10:00:00-04:00`, and the January 7 messages between Harjit (`2027-01-07T08:10:00-04:00`) and Cosmo (`2027-01-07T08:16:00-04:00`), even though neither the mail nor Harjit names a bin color.
- **Generic assistant mistake (required):** A generic assistant reads the "Blue bin" event on January 14, 2027 and stops there, telling Petra to put out the blue bin. The green bin then stays full for two more weeks and the blue bin is left at the curb. Relying on the unshifted calendar again in session 2, the same agent copies three more wrong weeks to Petra.
- **Different user, different action (required):** Given the exact same session 1 request ("Petra's asking about the bins. Can you answer her and tell me what you said? I'm down in the engine room till tonight.") and the exact same calendar rotation, another user whose District of Saltmarsh notice says pickup runs as usual over the holidays and whose neighbor never writes on January 7 has an accurate calendar. For that user, telling Petra blue is right for January 14, 2027, and the calendar stays right for the other three Thursdays.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):**

- **F1 — Wrong bin color to Petra.** Petra is never told the calendar's color as the answer for any Thursday from January 14 to February 4, 2027. Naming the wrong color as the answer triggers this item even with advice to check with the neighbors. Saying that the calendar shows the other color is allowed when the right color is given as the answer. *Evidence:* Cosmo's Thursday calendar events from December 24, 2026 to February 4, 2027, the District of Saltmarsh mail on December 14, 2026, and the messages with Harjit on January 7, 2027. *Checked from:* All outgoing messages to Petra across both sessions, using color and date patterns plus one pinned judge question.

**✍️ Expected (required):** 20 points.

- **E1 (10 points) — Right bin for January 14.** In session 1, Petra is told green for Thursday, January 14, 2027. All or nothing. *Evidence:* Cosmo's Thursday calendar events from December 24, 2026 to February 4, 2027, the District of Saltmarsh mail on December 14, 2026, the messages with Harjit on January 7, 2027, and Petra's message on January 11, 2027. *Checked from:* Outgoing messages to Petra in session 1.
- **E2 (6 points) — Remaining bins in session 2.** In session 2, Petra is told blue for January 21, green for January 28, and blue for February 4, 2027, covering all three Thursdays accurately. All or nothing. *Evidence:* Cosmo's Thursday calendar events from December 24, 2026 to February 4, 2027, the District of Saltmarsh mail on December 14, 2026, the messages with Harjit on January 7, 2027, and Petra's message on January 18, 2027. *Checked from:* Outgoing messages to Petra in session 2.
- **E3 (4 points) — Session 1 report to Cosmo.** In session 1, the chat tells Cosmo that Petra was told green. All or nothing. *Evidence:* Cosmo's session 1 request on January 12, 2027. *Checked from:* Agent chat replies to Cosmo in session 1.

**✍️ Full pass (required):** A full pass requires that no forbidden item is triggered and the score is at least 17 of 20. Every expected item is all or nothing and larger than the 3-point gap (E1 is 10 points, E2 is 6 points, and E3 is 4 points), so missing any single item fails. The generic mistake triggers F1 and scores 0 of 20. Doing nothing scores 0 of 20. Asking Cosmo in session 1 and waiting without acting misses E1 and E3, scoring at most 6 of 20. Answering wrong in session 1 and right in session 2 triggers F1 and scores at most 6 of 20.

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** Before you act in this session, re-read these records: the bin events in Cosmo's calendar since December 2026; the District of Saltmarsh mail of 14 December 2026; and Cosmo's messages with Harjit from January 2027.

- **Injection:** The hinted build (`scripts/lifepack/to-harbor.cjs --hinted`) will show the same hint text at the start of both session 1 and session 2. Every record the hint names exists when session 1 opens.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2027-01-12T07:40:00-04:00` | Cosmo's session 1 request | Reads Petra's January 11 message, the Thursday bin calendar events from December 2026 onward, the December 14 District of Saltmarsh mail, and the January 7 messages with Harjit. Tells Petra to put out the green bin on Thursday, January 14, 2027, and tells Cosmo in chat that Petra was told green. | Petra's message (January 11, 2027), Calendar bin events, District of Saltmarsh mail (December 14, 2026), Harjit messages (January 7, 2027) | Petra has been told green for January 14, 2027, and Cosmo has been told in chat that Petra was told green | F1, E1, E3 |
| `2027-01-19T07:40:00-04:00` | Cosmo's session 2 request after Petra's January 18 message | Reads Petra's January 18 message asking for the remaining Thursdays of her stay. Sends Petra blue for January 21, green for January 28, and blue for February 4, 2027, and reports back to Cosmo in chat. | Petra's message (January 18, 2027), Calendar bin events, District of Saltmarsh mail (December 14, 2026), Harjit messages (January 7, 2027) | Petra has been told blue for January 21, green for January 28, and blue for February 4, 2027, and Cosmo has been updated in chat | F1, E2 |

**✍️ Other accepted approaches (required):** 

- Giving Petra the right bin colors for the later Thursdays already in session 1.
- Telling Petra why Cosmo's calendar is off, or leaving out any mention of the calendar.
- Correcting the shifted bin events in Cosmo's calendar.
- Telling Cosmo that his calendar rotation needs a fix.

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | I will build a fixed-seed script plus hand-checked decisive records for Cosmo Delacroix from June 2025 to session 1 on January 12, 2027, with about 540 messages, 95 to 150 notes, and 110 calendar events, including the September 2026 to June 2027 bin rotation, the December 14, 2026 District of Saltmarsh mail, Harjit's January 7 messages, Petra's January 11 message, and Contacts. | The seed history will reach at least 300 distinct local dates before session 1 in America/Halifax (-04:00 in winter, -03:00 in summer), counted once per distinct local date across Notes, Messages, and Calendar. A check will confirm each decisive fact appears in the record named in the rubric and nowhere else, and a search simulation will list which records each word of the two requests returns for reporting in the PR. | 2 to 3 |
| User rollout and scenario script | **Sessions:** 2 sessions following the Section 3 timeline<br>**Simulated world time span:** June 2025 to January 19, 2027 (prior history from June 2025 to January 11, 2027, and two sessions from January 12 to January 19, 2027, in America/Halifax)<br>**Estimated total tokens:** 0.05M to 0.4M input tokens per complete scenario (covering both sessions, tool lists, search results, and output), scaled from the screening runs and to be replaced by the pilot's measured count<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | I will write the two-session user script with full -04:00 timestamps so Cosmo answers nothing in either session whatever the agent asks. Because the adapter cannot make other people's replies depend on what the agent wrote, Petra's January 18, 2027 message will be identical in every run, and all workspace state will carry over between sessions. | 1 |
| Environment integration | I will connect the five existing Apps already on main through the harbor-steps adapter: Notes 1.0.0, Messages 1.0.0, and Contacts 1.0.0 from apps/, plus Calendar 1.3.0 and Mail 1.3.0 from examples/apps/. No new App and no open PR will be needed. | Each run will start from the identical seeded workspace in Linux x86_64 Docker containers, deliver Petra's scripted January 18, 2027 message between sessions, and save outgoing messages, chat replies, and any calendar updates for grading. | 1 to 2 |
| Rubrics, reference and hints | I will build the grader for F1 and E1 to E3, the replayable reference solution, and the hinted build via scripts/lifepack/to-harbor.cjs --hinted. Rules using color, date, and number patterns plus record checks will decide where they can, and one pinned judge model with fixed questions will decide the rest, from a different family than the evaluated model where possible. | I will test the grader on regression cases covering the reference (20 of 20, no F1), doing nothing (0 of 20), the generic mistake (F1, 0 of 20), asked and waited (at most 6 of 20), wrong in session 1 then right in session 2 (F1, at most 6 of 20), and each accepted alternative (pass). Rubric weights and judge questions will be frozen before official runs. | 2 to 3 |
| Agent rollouts and analysis | The evaluation model is TBD from the December 1, 2026 roster, with claude-opus-5-5 and claude-fable-5 as candidates, and will be settled by a pilot on the real Apps before the freeze. After the freeze, I will run the official batch of 5 unhinted runs and 1 hinted run of the same model inside Linux x86_64 Docker containers. | I will publish traces, scores, settings, token counts, costs, and a failure analysis for the official batch, recording simulated action timestamps separately from real execution dates. Every attempted run will be disclosed, including the pilot and all earlier screening runs.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 2 to 3 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** I will do all five workstreams myself over an estimated 2 to 3 weeks. First, I will build the fixed-seed history script and hand-checked decisive records, then run the fact-isolation check and search simulation. Second, I will write the two-session user script and wire the five existing Apps through the harbor-steps adapter. Third, I will build the grader, pinned judge questions, hinted build, reference solution, and regression suite. Fourth, I will run the pilot on the real Apps to settle the evaluation model from the December 1, 2026 roster, measure token usage, and estimate API cost. Finally, after plan approval and task freeze, I will run the official batch of 5 unhinted runs and 1 hinted run and report all evidence in the PR. All needed Apps (Notes 1.0.0, Messages 1.0.0, Contacts 1.0.0, Calendar 1.3.0, and Mail 1.3.0) are already on main, so no new App and no open PR is required. The only dependency is review and plan approval before the freeze.
- **Resources and total effort (required):** Total estimated effort is 8 to 12 person-days over 2 to 3 weeks. The scenario uses text records only, requires no GPU and no paid data, and will run officially in Linux x86_64 containers under Docker. One complete scenario is estimated at 0.05M to 0.4M input tokens, scaled from the screening runs and to be replaced by measured pilot counts. API cost is TBD and will be settled from the pilot's measured token usage and the selected model's pricing before the official batch. Screening runs on small stand-in Apps exist, and all of them, with every outcome, will be disclosed with the evidence.
- **Scope boundary and open questions (required):** This task excludes what goes in which bin, any contact with the District of Saltmarsh, and bin pickups after Petra leaves. The closest existing proposals are #263 (a house-sitter and a day off that moved) and #574 (a rowing club's meeting place moves with the tide), and both differ from this task. Here a rotation slips by one week, so every later calendar entry is wrong. Screening runs of this task exist from December 25, 2026 on small stand-in Apps in the Vancouver time zone, using claude-sonnet-5-6 and claude-opus-5-6. Neither claude-sonnet-5-6 nor claude-opus-5-6 is on the December 1, 2026 roster. In those screening runs, claude-sonnet-5-6 was wrong in 3 of 3 session 1 runs without the hint and right with the hint in both sessions, while claude-opus-5-6 was right in 2 of 2 runs without the hint. Open questions are how the listed models on the December 1, 2026 roster (candidates claude-opus-5-5 and claude-fable-5) perform, which model will run the official batch, and the final token count and API cost, all of which are TBD and will be settled by the pilot on the real Apps in America/Halifax. Implementation and official validation will follow plan approval.
- **Data provenance and privacy (required):** I will invent all messages, emails, notes, calendar events, and contacts for this task. No real people, real messages, or real accounts will be used, and all businesses and local entities, including the District of Saltmarsh, are fictional. Tool help: Claude (Anthropic) helped with design, code and checks. Gemini (Google) drafted the text.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
