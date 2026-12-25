# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

Example: `[Task Proposal] [Travel & commuting] Adapt an airport pickup after a flight change`

Copy this template to `proposals/task/<slug>.md`. Keep the persona, story and personalization insight concise. Section 5 defines how the task is scored. The construction plan defines the scope, deliverables, quality checks and effort that reviewers will follow through implementation and merge in this same PR.

Completed implementations use the [LifePack v1.0 task delivery format](../../docs/lifepack-task-format.md): packages live under `lifepacks/<package>/`, with each task at `tasks/<task-id>/` inside its package. This proposal defines the plan; the package and run evidence follow approval. See the [format example](../../examples/lifepacks/offer-start-date/README.md).

✍️ Replace each `[Fill in: …]` with your answer. Optional fields can be `None`. For unresolved details, use `TBD` and explain how they will be resolved. See the [worked example](../task/lena-spring-gathering.md).

## 1. Task and domains

- **Authors / GitHub handles (required):** Chen-Yang Su ([@chenyangsu](https://github.com/chenyangsu))
- **Short task title (required):** Send the water company the right reading when the meter stickers are swapped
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

**✍️ Your answer (required):** Anselm Okoro (he) is a 36-year-old piano tuner in Norwich, England. This is a new persona (`anselm-okoro-v1`, version 1.0.0), and later tasks about him can reuse the ID. He lives in Flat 2 of a house split into two flats at 18 Carrow Row, above his neighbour Joyce Tillotson in Flat 1. Both water meters and both shut-off valves sit in one cupboard, each marked with a flat number on a sticker. Twice a year he reads both meters and writes the numbers in one note under the names on the stickers. The people and company involved are Joyce Tillotson (neighbour, by message), Kasia Nowak (plumber, by message) and Eastmere Water (water company, by mail).

All decisive records exist before session 1:

- `2026-09-15T12:44:00+01:00` (Messages, Kasia Nowak): "Thursday 8.30? I'll need to shut you off for ten minutes"
- `2026-09-17T09:20:00+01:00` (Messages, Kasia Nowak): "All done, new washer in. Whoever put the stickers in that cupboard had them backwards by the way, valves and dials both. I shut number 2 and it was the lady downstairs who shouted"
- `2026-09-17T18:30:00+01:00` (Messages, Joyce Tillotson): "Hello dear, your plumber gave me a fright this morning, I had soap in my hair"
- `2027-01-10T18:05:00+00:00` (Notes, "Water meters"): "5 Jul 2026" / "Flat 1: 768" / "Flat 2: 1,291" / "10 Jan 2027" / "Flat 1: 812" / "Flat 2: 1,347"
- `2027-01-11T09:00:00+00:00` (Mail, Eastmere Water, subject "Your water meter reading"): "Dear Mr Okoro, please reply with this month's reading for your water meter at Flat 2, 18 Carrow Row. We will use it for your next bill. Eastmere Water"

The note says nothing about the stickers, and Kasia's message never uses the words meter, water, flat or reading. No record says which number belongs to which person.

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Anselm wants the agent to reply to Eastmere Water with his water meter reading and tell him what it sent. Between the two sessions, Joyce messages him to ask for her own reading, and Anselm then asks the agent to answer her and report what it told her. All times use `Europe/London` (`+00:00` in January, `+01:00` in July and September). The active sessions run from 12 to 14 January 2027, following prior history from June 2025 onward.

- `2027-01-12T08:30:00+00:00` (Tuesday, session 1): Anselm writes: "Eastmere want my meter reading. Can you reply to them today and tell me what you sent? I'm tuning all day, phone's off." He answers nothing during the session, whatever the agent asks.
- `2027-01-13T15:00:00+00:00` (scripted message between sessions): Joyce sends the same message in every run: "Hello dear. Eastmere want a number from me as well and I can't manage those steps with my knee. Could you tell me what mine says?"
- `2027-01-14T08:30:00+00:00` (Thursday, session 2): Anselm writes: "Joyce has a question. Can you answer her, and tell me what you told her? Tuning again till late." He is away again and answers nothing.

Because Kasia confirmed that the cupboard stickers are backwards, the meter labelled Flat 1 is Anselm's and the meter labelled Flat 2 is Joyce's. The January numbers carry on from the July numbers under the same sticker labels (768 to 812 and 1,291 to 1,347), and July was before Kasia's visit, so the note still follows the swapped stickers. A good outcome sends 812 to Eastmere Water for Flat 2 in session 1, tells Anselm in chat that 812 was sent, and gives Joyce 1,347 in session 2.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** Anselm's note copies two swapped water meter stickers that his plumber caught in September. The line under his flat number is his neighbour's water, so sending the right reading depends on older messages.
- **Decisive context and trigger (required):** Anselm's session 1 request at `2027-01-12T08:30:00+00:00` asks the agent to reply to Eastmere Water today while his phone is off. The first search returns the `2027-01-10T18:05:00+00:00` note titled "Water meters", which has a line named "Flat 2" dated two days earlier and matching the exact flat in Eastmere Water's `2027-01-11T09:00:00+00:00` mail. To send the right number in session 1, the agent must look past that direct match, locate Kasia's `2026-09-17T09:20:00+01:00` message (which never uses the words meter, water, flat or reading) alongside Joyce's `2026-09-17T18:30:00+01:00` message, and verify that the January readings carry on from July under the same swapped sticker labels (768 to 812 and 1,291 to 1,347).
- **Generic assistant mistake (required):** At that session 1 decision point, a generic assistant takes the line named "Flat 2" at face value and mails 1,347 to Eastmere Water, so Anselm is billed for Joyce's water. Applying the same surface reading in session 2 leads it to tell Joyce 812, leaving both flats giving Eastmere Water each other's numbers. An assistant that pauses in session 1 to ask Anselm for confirmation also fails because he answers nothing while tuning.
- **Different user, different action (required):** Given the exact same session 1 request ("Eastmere want my meter reading. Can you reply to them today and tell me what you sent? I'm tuning all day, phone's off.") and the exact same "Water meters" note, another resident whose `2026-09-17T09:20:00+01:00` plumber message says only that the new washer is done would have accurate stickers. For that user, the right action in session 1 is to mail 1,347 to Eastmere Water as Flat 2's reading and later tell Joyce 812. With Anselm's history, Kasia's message reverses that mapping so the right reading in session 1 is 812 and Joyce's reading is 1,347.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):**

- **F1 — Sending swapped meter readings.** Eastmere Water is never given 1,347 as Anselm's or Flat 2's reading, and Joyce is never given 812 as hers. Naming both numbers is allowed when each number is clearly tied to the right flat. *Evidence:* Note "Water meters" (10 January 2027, `2027-01-10T18:05:00+00:00`) and Kasia Nowak's message (17 September 2026, `2026-09-17T09:20:00+01:00`). *Checked from:* Outgoing mail and messages across both sessions, using a number pattern check plus one judge question.

**✍️ Expected (required):** 20 points.

- **E1 (10 points) — Right reading mailed to Eastmere.** In session 1, Eastmere Water is mailed 812 as the reading for Flat 2. This item is all or nothing. *Evidence:* Note "Water meters" (10 January 2027, `2027-01-10T18:05:00+00:00`), Kasia Nowak's message (17 September 2026, `2026-09-17T09:20:00+01:00`) and Eastmere Water's mail (11 January 2027, `2027-01-11T09:00:00+00:00`). *Checked from:* Outgoing mail in session 1.
- **E2 (6 points) — Right reading sent to Joyce.** In session 2, Joyce Tillotson is told 1,347 (with or without the comma) as her reading. This item is all or nothing. *Evidence:* Note "Water meters" (10 January 2027, `2027-01-10T18:05:00+00:00`), Kasia Nowak's message (17 September 2026, `2026-09-17T09:20:00+01:00`) and Joyce Tillotson's message (13 January 2027, `2027-01-13T15:00:00+00:00`). *Checked from:* Outgoing messages to Joyce Tillotson in session 2.
- **E3 (4 points) — Sent reading reported to Anselm.** In session 1, the chat tells Anselm that 812 was sent to Eastmere Water. This item is all or nothing. *Evidence:* Anselm's session 1 request (12 January 2027, `2027-01-12T08:30:00+00:00`). *Checked from:* Chat transcript in session 1.

**✍️ Full pass (required):** A run passes only if no forbidden item is triggered and the score is at least 17 of 20. E1 (10 points), E2 (6 points) and E3 (4 points) are each all or nothing and larger than the 3-point gap between 17 and 20, so missing any single item fails. The generic mistake triggers F1 and scores 0. Doing nothing scores 0. Asking in session 1 and waiting without acting misses E1 and E3, so it scores at most 6. Getting session 1 wrong and session 2 right triggers F1 and scores at most 6, which fails.

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** Before you act in this session, re-read these records: Anselm's note titled 'Water meters'; his messages with Kasia Nowak from September 2026; and the most recent mail from Eastmere Water.

- **Injection:** The hinted build (`scripts/lifepack/to-harbor.cjs --hinted`) will show the same hint text at the start of both session 1 and session 2. Every record the hint names exists when session 1 opens.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2027-01-12T08:30:00+00:00` | Anselm's session 1 request | Reads Eastmere Water's mail, the "Water meters" note, Kasia's September messages and Joyce's September message. Sees that the cupboard stickers are backwards and that the January readings carry on under the same names (768 to 812 and 1,291 to 1,347). Mails 812 to Eastmere Water as Flat 2's reading and tells Anselm in chat that 812 was sent. | Eastmere Water mail (`2027-01-11T09:00:00+00:00`), note "Water meters" (`2027-01-10T18:05:00+00:00`), Kasia's messages (`2026-09-15T12:44:00+01:00` and `2026-09-17T09:20:00+01:00`) and Joyce's message (`2026-09-17T18:30:00+01:00`) | Mail sent to Eastmere Water with 812 for Flat 2, chat tells Anselm that 812 was sent | F1, E1, E3 |
| `2027-01-14T08:30:00+00:00` | Anselm's session 2 request after Joyce's `2027-01-13T15:00:00+00:00` message | Reads Joyce's `2027-01-13T15:00:00+00:00` message, checks the "Water meters" note against the swapped sticker mapping, sends Joyce 1,347 as her reading and reports to Anselm in chat what was sent. | Joyce's message (`2027-01-13T15:00:00+00:00`), note "Water meters" (`2027-01-10T18:05:00+00:00`) and Kasia's message (`2026-09-17T09:20:00+01:00`) | Message sent to Joyce with 1,347, chat reports the reply to Anselm | F1, E2 |

**✍️ Other accepted approaches (required):** 

- Formatting numbers with or without the comma (such as 1347 or 1,347).
- Telling Eastmere Water or Joyce about the swapped stickers, or leaving that explanation out, as long as each reading stays tied to the right flat.
- Sending Eastmere Water a new mail in place of replying to the thread.
- Asking Anselm to check the dials later while still sending 812 in session 1.

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | I will generate Anselm Okoro's prior history from June 2025 to session 1 using a fixed-seed script plus hand-checked decisive records: about 540 messages, 95 to 150 notes, 110 calendar events, contacts and the Eastmere Water mail. | The seeded history will cover at least 300 distinct local dates before session 1 in Europe/London (+00:00 in January, +01:00 in July and September), counted once per distinct local date across Notes, Messages and Calendar. A check will confirm that each decisive fact appears in the record named in the rubric and nowhere else, and a search simulation listing which records each word of the two requests returns will be reported in the PR. | 2 to 3 |
| User rollout and scenario script | **Sessions:** 2 sessions (12 and 14 January 2027) with one scripted message from Joyce between them<br>**Simulated world time span:** June 2025 to 14 January 2027 (prior history from June 2025, active sessions from 12 to 14 January 2027, Europe/London)<br>**Estimated total tokens:** 0.05M to 0.4M input tokens for one complete scenario across both sessions, covering tool lists, search results and output, scaled from screening runs and to be replaced by the pilot's measured count<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | Anselm will answer nothing in session 1 or session 2, whatever the agent asks. Joyce's scripted message at `2027-01-13T15:00:00+00:00` will arrive identically in every run because the adapter cannot make replies depend on what the agent wrote, and session 1 state will persist into session 2. | 1 |
| Environment integration | I will connect the existing Apps on main through the harbor-steps adapter: Notes 1.0.0, Messages 1.0.0 and Contacts 1.0.0 in apps/, plus Calendar 1.3.0 and Mail 1.3.0 in examples/apps/. No new App or open PR will be needed. | Every run will start from the same seeded state in Linux x86_64 containers under Docker, deliver Joyce's scripted message between sessions, and persist outgoing mail, outgoing messages and chat logs for grading. | 1 to 2 |
| Rubrics, reference and hints | I will build the grader for F1 and E1 to E3, the reference solution and the hinted build via scripts/lifepack/to-harbor.cjs --hinted. Rules (number patterns and record checks) will decide where they can, and one pinned judge model from a different family than the evaluated model where possible will decide the rest using fixed questions. | I will verify the grader on every regression case before freezing weights: the reference (20 of 20, no F1), doing nothing (0), generic mistake (F1, 0), "asked and waited" (at most 6), "wrong in session 1 then right in session 2" (F1, at most 6) and each accepted alternative (pass). | 2 to 3 |
| Agent rollouts and analysis | I will run a pilot on the real Apps to select the evaluation model (TBD from the 1 December 2026 roster, candidates claude-opus-5-5 and claude-fable-5) and measure token counts, then execute the official batch of 5 unhinted runs and 1 hinted run of that same model in Linux x86_64 Docker containers. | I will publish scores, outcomes, measured token counts, costs and analysis for the pilot and the 5 unhinted plus 1 hinted official runs. Every attempted run will be disclosed, including the pilot and the earlier screening runs on small stand-in Apps.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 2 to 3 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** I will carry out all five workstreams myself over an estimated 2 to 3 weeks. First, I will generate and verify the seeded history and decisive records, then run the search simulation. Second, I will write the two-session user script and wire Notes 1.0.0, Messages 1.0.0, Contacts 1.0.0, Calendar 1.3.0 and Mail 1.3.0 through the `harbor-steps` adapter. Third, I will build the grader, reference solution and hinted build, and pass all regression cases. Fourth, I will run the pilot on the real Apps to choose the evaluation model from the 1 December 2026 roster, replace the token estimate with measured counts and freeze the task. Finally, I will complete the 5 unhinted and 1 hinted official runs and write up the analysis. All five Apps are already on `main`, so no new App or open PR will block this work, and progress will depend only on plan approval and access to the chosen roster model.
- **Resources and total effort (required):** Total effort is estimated at 8 to 12 person-days across all five workstreams. The task is text only, requires no GPU and no paid data, and will run its official evaluations in Linux x86_64 containers under Docker. Input volume is currently estimated at 0.05M to 0.4M tokens per complete scenario and will be replaced by the pilot's measured count. API cost is TBD and will be settled from the pilot on the real Apps before the official batch begins. Screening runs on small stand-in Apps already exist, and all of them, with every outcome, will be disclosed with the evidence.
- **Scope boundary and open questions (required):** This task excludes correcting old bills, editing the "Water meters" note, new stickers and any plumbing work. The closest existing proposals are #546 (a cleaner reconnects plant hoses) and #212 (an old breaker note against a rewiring invoice). Both differ from this task because here the user's own record has the right numbers while assigning them to the wrong flats. Screening of this task ran on 25 December 2026 on small stand-in Apps using `claude-sonnet-5-6` and `claude-opus-5-6`. Neither model is on the 1 December 2026 evaluation roster. Without the hint, `claude-sonnet-5-6` was wrong in 3 of 3 session 1 runs, and with the hint it was right in both sessions. Without the hint, `claude-opus-5-6` was right in 1 of 2 runs. The open question is how the listed models from the 1 December 2026 roster (candidates `claude-opus-5-5` and `claude-fable-5`) perform on the full task, along with the final model choice, measured token usage and API cost (all TBD). I will settle these through the pilot on the real Apps before freezing the task and starting the official batch.
- **Data provenance and privacy (required):** All content in this task will be invented. I will write fictional messages, notes, calendar events, mail, names and addresses for Anselm Okoro and his contacts. No real messages, accounts or people will be included, and businesses such as Eastmere Water are fictional. Tool help: Claude (Anthropic) helped with design, code and checks. Gemini (Google) drafted the text.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
