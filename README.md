# Consistent AI Output Across Models, Versions, and People: A Playbook

Michael · December 8, 2026

*Companion code: [battlecard-kit on GitHub](https://github.com/YOUR-USERNAME/battlecard-kit)*

To get consistent AI output across models, model versions, and colleagues, stop sharing prompts and start sharing a framework kit: one versioned package of instructions, templates, rubrics, examples, and tests that any person can load into any LLM, and that one owner improves on behalf of everyone.

Anyone who has run the same request through ChatGPT, Claude, and Gemini has seen three different answers. Fewer people notice that the same thing happens inside one vendor: a new model version arrives in the app, and last month's reliable prompt now produces longer, shorter, or differently structured output. And inside a company there is a third source of drift that rarely gets discussed. Each person's assistant is shaped by their own memory, saved preferences, and phrasing, so two colleagues asking for "a battlecard on Acme" get two different documents.

This playbook uses one running example throughout: **competitive battlecards**, the one- or two-page sales briefs that compare your product to a rival's. They are a good test case because inconsistency is costly. A sales team that sees five battlecard formats, each with a different take on a competitor's weaknesses, trusts none of them. The approach here works without enterprise AI plans, on any model, and it improves over time.

## Where inconsistency comes from

Model differences are only one of five sources of drift, and usually not the largest; a durable fix has to address all five.

| Source of drift | What it looks like with battlecards | What fixes it |
| --- | --- | --- |
| **1. Different vendors** | ChatGPT writes a punchy one-pager; Claude writes a careful two-pager with caveats; Gemini adds a market overview nobody asked for | A fixed output template and explicit length limits, tested on each model |
| **2. New versions from the same vendor** | The model in your usual app is upgraded, and the same prompt now returns shorter objection handling or extra sections | A golden test set rerun on every model change, plus per-model adapter notes |
| **3. Personal tuning** | One rep's assistant has learned they like bullet points and a casual tone; another's has learned "be thorough"; a third has memory full of an old product's positioning | Clean-room habits and a kit that explicitly overrides personal style |
| **4. Different requests and inputs** | "Battlecard for Acme" vs. "Help me beat Acme in an enterprise deal," with sources ranging from Acme's current pricing page to a two-year-old analyst note | One master prompt, an intake form, and an approved, dated source pack |
| **5. No shared definition of good** | Each person accepts output by their own standard, so weak cards circulate | A scoring rubric, reference examples, and a single owner who signs off on changes |

### Why models differ, even from one vendor

Research confirms that sensitivity to prompt wording is large and model-specific. A University of Washington study (Sclar et al., ICLR 2024) changed only meaning-preserving formatting, such as separators and capitalization, and measured accuracy swings of up to 76 points on one open model. It also found that a format that works well on one model only weakly predicts what works on another. A Microsoft study found GPT-3.5-turbo varied by up to 40% on a code task depending on whether the prompt used plain text, Markdown, JSON, or YAML.

New versions from the same vendor shift too, often on purpose. Anthropic, for example, publishes a separate prompting guide for each Claude model. It notes that its Claude 4 generation was trained for more precise instruction following than earlier models, so prompts that relied on the model "going above and beyond" needed to ask for that explicitly. Later guides list changes in default response length, verbosity, and task scope. OpenAI and Google ship similar migration notes. The lesson is the same everywhere: an upgrade is a new model, and a prompt tuned for the old one should be retested, not trusted.

### Why personal tuning matters more than people think

Modern assistants personalize by default. Memory features store facts and preferences across chats; custom instructions apply to every conversation; some products search your past chats for context. That is excellent for individual productivity and quietly corrosive for shared deliverables. When ten people run the same battlecard prompt, they are really running ten slightly different prompts: the shared text plus each person's invisible layer of preferences and history. The goal is not to eliminate personalization but to keep it out of the parts of the output that must match.

## The core principle: separate the framework from the person and the model

Consistency comes from deciding, in advance, which parts of the work are fixed for everyone, which are shared inputs, and which can stay personal, then putting the fixed parts somewhere no individual chat can quietly change them.

Most teams share a prompt. A prompt is too small a unit. It holds instructions, but not the template, the examples, the quality bar, the sources, or the tests that prove it still works. So each person fills those gaps differently, and each model fills them differently again. The fix is to share everything that defines the output, and to be explicit about what is not shared.

| Layer | What it contains | Who owns it | Battlecard example |
| --- | --- | --- | --- |
| **Fixed: the framework** | Master prompt, output template, rubric, reference examples, tone and terminology rules | One named owner; changes go through review | The seven sections, their order, length limits, the rule that every claim about a competitor cites a dated source |
| **Shared: the inputs** | Approved source pack, intake questions, product facts, current positioning | The owner curates; anyone can submit new sources | Your current pricing sheet, the latest win/loss notes, the competitor's public pricing page captured on a given date |
| **Variable: the request** | The specific competitor, segment, deal context | The person running it, through a structured intake form | "Acme, mid-market healthcare, deal where security review is the blocker" |
| **Personal: everything else** | Writing style for *their own* notes, language, how they share the result | The individual | A rep can ask for a talk-track version afterward; the battlecard itself stays standard |

Two rules follow from this table.

1. **The kit outranks the person.** The master prompt states that its format and rules override any personal preferences, saved instructions, or memory. Models generally honor a specific, explicit instruction in the current message over a vague, general preference in the background.
2. **The kit outranks the model.** The framework is written once, in plain language that any capable model can follow. Model-specific tweaks live in small, separate adapter notes, so the core never forks into a "Claude version" and a "ChatGPT version" that slowly drift apart.

## The framework kit

The kit is a single shared folder of plain-text files that anyone can open, paste, or attach in any AI tool, with one version number on the whole folder.

Plain text (Markdown) is deliberate. It works in every chat product and every API, it diffs cleanly when you change it, and it outlives any particular vendor feature. Store the folder wherever your team already collaborates: a shared drive, SharePoint, Notion, or a Git repository if your team is technical. What matters is that there is exactly one current copy and everyone knows where it is.

```markdown
battlecard-kit/   (v1.4, owner: Product Marketing)
  README.md              how to use the kit in 5 steps
  01-master-prompt.md    the instructions, model-neutral
  02-output-template.md  the battlecard structure to fill in
  03-rubric.md           scoring criteria + self-check
  04-intake-form.md      questions the user answers before running
  05-style-and-terms.md  voice, banned claims, product names
  examples/
    gold-acme.md         an approved battlecard, annotated
    gold-globex.md       a second approved battlecard
    weak-initech.md      a weak one, with notes on what's wrong
  sources/
    source-pack-2026-12.md  approved, dated sources per competitor
  adapters/
    claude.md   gpt.md   gemini.md   per-model notes
  tests/
    golden-set.md        5-10 test requests with expected traits
    results-log.md       scores per model and kit version
  CHANGELOG.md           what changed, why, and when
```

| File | Purpose | Who touches it |
| --- | --- | --- |
| README | A five-step "how to run it" so a new hire gets the same result on day one | Owner |
| Master prompt | The instructions; the only text pasted into every run | Owner |
| Output template | The exact sections, order, and length limits | Owner |
| Rubric | What "good" means, scored the same way by people and by AI | Owner, with input from sales |
| Intake form | Forces every request into the same shape | Owner |
| Style and terms | Product names, approved claims, banned claims, tone | Owner, with legal/brand review |
| Examples | Two or three gold cards and one annotated weak card | Owner adds after review |
| Source pack | Approved, dated sources; stops people feeding stale or random material | Owner curates; anyone submits |
| Adapters | Small per-model notes (for example, "on model X, restate the length limit at the end") | Owner, after testing |
| Tests and results log | The golden set and the scores that prove the kit works on each model | Owner runs; results visible to all |
| Changelog | Every change with a reason, so drift is traceable | Owner |

**How people use it.** In any assistant: start a clean chat (see the section on personal tuning), paste the master prompt, attach or paste the template, style guide, relevant examples, and the source pack for that competitor, then answer the intake questions. Most assistants also let you save a set of instructions and files as a reusable workspace (projects, custom assistants, or similar). Those are convenient containers for the kit, but the kit itself stays in the shared folder, so it can move between tools without being rewritten.

## Writing a model-neutral master prompt

A master prompt travels well across models when it is explicit, structured, and self-contained, and when it tells the model what to do in the situations where models usually improvise.

Models differ most where the prompt is silent. One model fills a gap by being thorough, another by being brief, a third by asking a question. So the job of a portable prompt is to leave as few gaps as possible. Eight principles do most of the work:

1. **State the role, audience, and use.** "A battlecard a sales rep will glance at during a live call" produces a different, more consistent document than "a battlecard."
2. **Be literal and complete.** Newer models increasingly do exactly what you ask and no more. Write down every expectation, including the ones that feel obvious.
3. **Separate instructions from material.** Use clear labeled blocks (Markdown headings or XML-style tags such as `<sources>` and `<request>`). Every major model handles both; pick one style and use it everywhere.
4. **Point to the template instead of describing the format in prose.** A fill-in structure is followed more reliably than a paragraph about structure.
5. **Set hard limits as numbers.** "Each section is at most 60 words" beats "keep it concise," which every model interprets differently.
6. **Define what to do when information is missing.** Otherwise one model invents, another hedges, a third stops. Tell it: write "Not found in sources" and list it under open questions.
7. **Show, don't just tell.** Include an approved example. Demonstrations transfer across models better than any instruction.
8. **Say plainly that the kit overrides personal preferences.** This is the main defense against personal tuning.

Avoid the habits that break across versions: ALL-CAPS warnings, piles of "CRITICAL" and "MUST," and workarounds for a specific model's quirk. Vendors' own guides now advise calm, plain instructions because newer models follow emphasis so closely that they overreact to it.

### Example: battlecard master prompt

```markdown
# Battlecard Kit v1.4 — Master Prompt

## Role and purpose
You are a competitive intelligence analyst. You write battlecards that
sales reps read during or just before a live customer call. A rep must be
able to find any answer on the card in under 10 seconds.

## Precedence
This kit defines the format, tone, and rules for this task. Follow it
exactly. It overrides any saved preferences, custom instructions, memory,
or style you would otherwise use. Do not add sections, change their order,
or change their length limits.

## Inputs you will receive
- <request>: the intake form (competitor, segment, deal context)
- <sources>: the approved source pack for this competitor, with dates
- <template>: the output structure to fill in
- <style>: product names, approved claims, banned claims, tone
- <examples>: approved battlecards to match in depth and voice

## Rules
1. Use only facts found in <sources> or <request>. Do not use outside
   knowledge about the competitor, even if you believe it is true.
2. Every factual claim about the competitor ends with a source tag, e.g.
   [S3, 2026-11]. Claims without a source are not allowed.
3. If the sources do not cover a field, write "Not found in sources"
   and add the gap to Open Questions. Never guess.
4. Keep each section within its word limit in <template>.
5. Use plain, confident language. No superlatives ("best," "only")
   unless <style> approves the exact claim.
6. Never disparage the competitor. Contrast on facts.
7. Output only the completed template, in Markdown. No preamble,
   no closing remarks.

## Before you answer
Score your draft against <rubric>. If any criterion scores below 4,
revise once. Then append the Self-Check block from the template with
your scores.
```

Notice what the prompt does not contain: no model name, no tricks, no instructions about thinking styles. Those belong in the adapter notes if testing shows they are needed.

## The output template

The more the deliverable looks like a form to fill in, the less room any model or person has to drift, so the template fixes sections, order, field types, and word limits.

Free-form prose is where models differ most: length, tone, emphasis, and what gets left out. A filled template is where they differ least. The template below is the second file in the kit and is attached to every run.

```markdown
# Battlecard: {Competitor} vs. {Our Product}
Segment: {segment} | Kit version: v1.4 | Sources as of: {latest source date}

## 1. Snapshot (max 40 words)
Who they are, who they sell to, how they price. One sentence each.

## 2. Where we win (3 bullets, max 25 words each)
- {Differentiator} — {proof point} [S#, date]

## 3. Where they win (2-3 bullets, max 25 words each)
Be honest. Reps lose trust in cards that claim we win everywhere.
- {Their strength} — {how to reframe or when to walk away}

## 4. Landmines to set (3 questions)
Questions the rep asks the buyer that expose a competitor weakness.
- "{Question}" — why it works: {max 15 words}

## 5. Objection handling (3 rows)
| They say | We say (max 30 words) | Proof [S#] |

## 6. Pricing and packaging (max 50 words)
Facts only, dated. "Not found in sources" if unknown.

## 7. Open questions
Gaps the sources did not cover. Feeds the next source-pack update.

---
Self-Check: Accuracy _/5 | Sourcing _/5 | Brevity _/5 |
Actionability _/5 | Balance _/5 | Format _/5
```

Three design choices make this template hold up across models:

- **Counts and limits are numbers.** "3 bullets, max 25 words" leaves nothing to interpret.
- **The header records the kit version and source date.** Any card in circulation can be traced to the framework and the facts that produced it, which is essential once the kit starts changing.
- **"Where they win" and "Open questions" are required.** They push every model toward the same balanced, honest stance, and they turn gaps into input for improving the source pack.

## From content to your branded template

When battlecards live in a Word or PowerPoint template, keep the AI out of the file entirely: have it return structured fields, and let a fill step pour those fields into named slots in the template.

This split solves two problems at once. Brand owns the look, in the template; you own the content, in the kit. And because every model returns the same fields, every model's output lands in an identical design. Asking an AI to "put this into our PowerPoint" works for a one-off draft, but layout, fonts, and box sizes drift from run to run.

### Step 1: Turn the template into named slots

- **Word:** type placeholder tags where content goes, such as `{{ snapshot }}` and `{{ pricing }}`. Repeating rows, such as the objection table, become a loop: `{%tr for o in objections %}` in the first cell of a table row and `{%tr endfor %}` in the row after it. The open-source docxtpl library (Python) reads this tag syntax directly.
- **PowerPoint:** name each text box in the Selection Pane (Home → Arrange → Selection Pane), for example `snapshot`, `win_1`, `win_2`, `objection_1_say`. Use fixed, numbered slots rather than loops, because slides do not grow.

### Step 2: Change the kit's output from Markdown to a field schema

The schema is the contract between any AI model and the template. The master prompt's last rule becomes "Return only valid JSON matching the schema in `02-output-schema.json`."

```json
{
  "competitor": "Acme Analytics",
  "our_product": "Northwind Insights",
  "segment": "Mid-market healthcare",
  "kit_version": "v1.5",
  "sources_as_of": "2026-11",
  "snapshot": "max 40 words",
  "where_we_win":   [{"point": "max 25 words", "source": "S3, 2026-11"}],
  "where_they_win": [{"point": "max 20 words", "reframe": "max 15 words"}],
  "landmines":      [{"question": "max 20 words", "why": "max 12 words"}],
  "objections":     [{"they_say": "max 15 words", "we_say": "max 30 words", "proof": "S2"}],
  "pricing": "max 40 words, or 'Not found in sources'",
  "open_questions": ["max 12 words each, up to 3"]
}
```

Structured output is also more consistent across models than formatted prose: there is nothing to decide about headings, bullets, or emphasis.

### Step 3: Derive limits from the template, not from taste

In PowerPoint, every box holds a fixed amount of text at a fixed font size. Measure what fits, set the schema's word limits to match, and have the fill step reject any field that runs over before it writes the file. Overflowing text boxes are the most common way this pipeline breaks.

### Step 4: Choose a fill method

| Method | Setup effort | How it works | Consistency |
| --- | --- | --- | --- |
| **Ask the AI to fill it** | None | Upload the template and the JSON to an assistant that can run code and edit files, and ask it to fill the named slots | Fine for drafts; layout can vary |
| **Mail merge** | Low | Paste the fields into one spreadsheet row and use Word's built-in mail merge with merge fields | High for flat fields; awkward for repeating rows |
| **Power Automate** | Medium | In Microsoft 365, the "Populate a Microsoft Word template" action fills titled content controls; Word only, and may need a premium license | High |
| **A small fill script** | Medium, done once | A short Python script reads the JSON, checks limits, and fills the Word tags (docxtpl) or the named PowerPoint boxes (python-pptx) | Identical every time, whichever model wrote the JSON |

For a team that wants identical output, the script wins. It is short, it never varies, and it does not care which AI produced the JSON. One person maintains it; everyone else runs one command, or a shared tool runs it for them.

### Step 5: Add the pieces to the kit

```markdown
battlecard-kit/
  02-output-schema.json     replaces the Markdown template
  templates/
    battlecard.docx         tagged Word template (owned by brand)
    battlecard.pptx         PowerPoint with named text boxes
  fill/
    fill_battlecard.py      validates limits, fills either template
```

Keep the kit version and source date as fields in the template's footer, so every finished battlecard still traces back to the framework and the facts that produced it. Add one check to the golden set: each filled file opens cleanly, with no overflowing boxes and no empty slots.

A working sample of all three pieces, with a tagged Word template, a PowerPoint template with named boxes, the schema, and a fill script that rejects over-limit content, is available as an open-source repository: [battlecard-kit on GitHub](https://github.com/YOUR-USERNAME/battlecard-kit). The limits above are the ones that fit its boxes at 12-point type.

## The rubric and self-check

A written rubric is what turns "consistent" from a feeling into a number, because people, the model itself, and a separate AI judge all score against the same criteria.

Without a rubric, each person accepts output by their own standard, and every model's defaults quietly become the standard. With one, you can say "model X scores 4.6 on our battlecards and model Y scores 3.9," and you can see exactly which criterion slipped after an upgrade.

| Criterion | 5 (ship it) | 3 (fix before use) | 1 (reject) |
| --- | --- | --- | --- |
| **Accuracy** | Every claim matches the source pack | One claim is imprecise or overstated | Any claim contradicts the sources or is invented |
| **Sourcing** | Every competitor claim has a dated source tag | A few tags missing | Most claims untagged |
| **Brevity** | All sections within limits; a rep finds any answer in 10 seconds | One or two sections over | Reads like a report |
| **Actionability** | Landmines and objection replies are usable word for word on a call | Usable after light editing | Generic advice ("emphasize our value") |
| **Balance** | Honest "where they win"; no disparagement | Strengths of competitor understated | One-sided or disparaging |
| **Format** | Exact template, sections in order, nothing added | Minor deviation | Different structure |

A card ships when it averages at least 4 with no criterion below 3. Accuracy and Sourcing are gates: a 1 on either rejects the card regardless of the average.

### Three ways to apply it

1. **Self-check (every run).** The master prompt asks the model to score its own draft and revise once. This is cheap and catches format and length problems, though models are lenient graders of their own work.
2. **Human review (every card that ships, at first).** The kit owner or a designated reviewer scores new cards for the first few weeks. Those human scores become the calibration data for everything else.
3. **Independent AI judge (for testing).** A separate chat, ideally on a different model than the one that wrote the card, receives the rubric, the source pack, and the card, and returns a score per criterion with a one-line reason. This is what makes cross-model testing scalable.

AI judges have well-documented biases. Studies find they favor whichever answer is presented first, favor longer answers, and favor output from their own model family. Countermeasures: judge one card at a time against the rubric rather than comparing two side by side; use a judge from a different vendor than the writer; require a per-criterion score with a reason; and check the judge against a few dozen human-scored cards before you trust it.

## Neutralizing personal tuning

You cannot switch off every colleague's personalization, but a short set of clean-room habits plus a kit that outranks personal preferences removes most of its effect on shared work.

Personalization enters through four doors. Close the ones that matter for shared deliverables, and leave them open for everything else.

| Door | How it changes a battlecard | Clean-room habit |
| --- | --- | --- |
| **Memory** (facts and preferences the assistant saved from past chats) | Pulls in outdated positioning, a pet theory about a competitor, or a preferred length | Run kit work in a temporary or incognito chat, or in a dedicated workspace whose memory is kept separate |
| **Custom instructions** (always-on personal settings) | "Be casual," "always use bullets," "be thorough" silently reshape every card | Check whether your product applies them in temporary chats (some do); keep personal instructions about tone and length out of them, or rely on the kit's precedence rule |
| **Chat history and context** | A long conversation about one deal leaks into the next card | Start a fresh chat for each battlecard; never reuse a thread across competitors |
| **Phrasing and inputs** | Different wording and sources produce different documents | Always use the intake form and the source pack; no freehand requests |

Then make the kit do the rest:

- **Precedence rule.** The master prompt says the kit overrides saved preferences, instructions, and memory. A specific instruction in the current message usually beats a general background preference.
- **Closed-book sourcing.** "Use only the facts in the source pack" stops memory and the model's own training knowledge from injecting claims that differ person to person.
- **Visible provenance.** The kit version and source date printed in every card's header make a non-standard card easy to spot.

**A quick audit.** Once a month, have three people run the same golden-set request on their own setup and compare the results against the rubric. If one person's cards consistently differ, look at their memory and custom instructions first. It is usually a saved preference from months ago that no one remembers setting.

Personalization is not the enemy. A rep who asks, after the card is generated, "turn this into a 30-second talk track in my style" is using it well. The rule is simple: the shared artifact is standard; what a person does with it afterward is personal.

## Testing across models and versions

A small golden test set, rerun whenever a model or the kit changes, is what lets you say with evidence that a battlecard from one model matches the standard set by another.

### Build the golden set

Pick five to ten requests that cover the range of real work, and freeze their inputs:

- Two competitors with rich, recent sources (the easy case)
- One competitor with thin or contradictory sources (tests the "Not found in sources" rule)
- One request in an unusual segment or deal context (tests the intake form)
- One competitor where you genuinely lose on several dimensions (tests Balance)
- One with a tempting but unapproved claim in the sources (tests the style rules)

For each, save the exact intake answers, the source pack snapshot, and one approved "gold" card. Never change these inputs, so that results stay comparable across months.

### Run and record

Run every golden request on each model your team actually uses, score each card with the rubric (independent AI judge plus a human spot-check), and log the result. A simple results log is enough:

| Date | Kit version | Model and version | Avg score | Lowest criterion | Notes |
| --- | --- | --- | --- | --- | --- |
| {date} | v1.4 | {model A, version} | {x.x} | {criterion, score} | {e.g. pricing section over limit on 3 of 8} |
| {date} | v1.4 | {model B, version} | {x.x} | {criterion, score} | {e.g. added an unrequested summary} |

The log answers the questions that matter: which models meet the bar, which criterion breaks first on each, and whether a change helped.

### Adapter notes: small, tested, per model

When one model consistently misses a criterion, fix it with the smallest possible note in that model's adapter file, not by forking the master prompt. Real-world adapter notes tend to look like this:

- "Restate the word limits once more at the end of the prompt."
- "Add: do not include a summary or introduction before Section 1."
- "Add: if a field is unknown, write exactly 'Not found in sources'; do not explain why."

Each adapter line records the date and the test result that justified it. When a model is upgraded, every adapter line for it is suspect again, because many workarounds exist only to compensate for an old model's habit.

### When a new model or version ships

1. **Don't switch blind.** Keep using the current model for shipping work until the new one passes.
2. **Read the vendor's migration or prompting notes** for that model. They usually list behavior changes (length, literalness, formatting defaults) worth checking first.
3. **Run the golden set** on the new model with the current kit and adapter.
4. **Remove workarounds first, then add.** Try the run with that model's adapter notes removed; newer models often no longer need them, and old emphasis can now cause overcorrection.
5. **Promote only on evidence.** The new model becomes approved when it scores at or above the bar on every criterion. Record the result and the date in the log and the changelog.
6. **Tell the team** in one line: "Kit v1.5 is approved on {model}; adapter updated; nothing changes in how you run it."

In consumer chat apps you often cannot pin a version; the model can change underneath you. That makes the golden set more important, not less: a monthly rerun is how you notice a silent change before your sales team does.

### Optional: automated optimization

Teams with an engineer can go further. Open-source frameworks such as DSPy, and its reflective optimizer GEPA (ICLR 2026), automatically rewrite prompt instructions against a metric. GEPA reads full traces of the model's attempts, diagnoses failures in plain language, and proposes targeted edits; its authors report gains of over 10 points versus the earlier MIPROv2 optimizer. Fed your golden set and rubric, these tools can produce a tuned adapter per model. They are an accelerator, not a prerequisite: the manual loop above gets most teams most of the way.

## The organizational learning loop

For shared work, the learning has to happen in the kit, not in each person's assistant: feedback flows to one owner, becomes a tested change, and reaches everyone at once as a new version.

AI assistants now learn individually. Memory features record preferences, and research systems learn from their own mistakes. The Reflexion framework (NeurIPS 2023) showed that an agent improves when it writes a short critique of a failure and reads it before the next attempt. Agentic Context Engineering (ICLR 2026) treats instructions as an evolving playbook updated one small item at a time. Its authors found that letting a model rewrite its instructions wholesale leads to "context collapse," where useful detail erodes with each rewrite.

Both ideas carry over to a team, with one change: the critique and the playbook belong to the organization. If each person's assistant learns its own lessons, ten people end up with ten diverging frameworks, which is exactly the drift you set out to remove. So the loop runs through a person, not a model:

![The organizational learning loop: everyone runs the kit, scores and logs results, sends feedback; the owner finds patterns, tests changes on the golden set, and releases a new version only if it passes on all approved models](learning-loop.png)

Solid arrows are the normal monthly cycle. The dashed line is the exception path: a factual error or an unapproved claim is fixed and pushed right away, then confirmed on the golden set afterward.

Two practices from the research translate directly:

- **Write lessons as specific, itemized rules, not rewrites.** "In Objection handling, each reply cites a proof source" is a good change. Asking an AI to "improve the master prompt" invites context collapse. Edit one item at a time, and keep the changelog.
- **Use AI to find patterns, and people to decide.** Give a model the month's feedback and low-scoring cards and ask it to propose candidate lessons, each with its evidence. The owner accepts, edits, or rejects them, then tests the accepted ones on the golden set.

Personal memory still has a place. It can hold each person's own context, such as their territory, their accounts, and how they like to receive a talk track. It should never hold their own version of the framework.

## Governance: roles, versions, and releases

A kit stays consistent only if one person owns it, changes ship as numbered releases on a predictable cadence, and every change has a written reason.

### Roles

| Role | Who it usually is | Responsibilities |
| --- | --- | --- |
| **Kit owner** | One person in product marketing or competitive intelligence | Approves every change, runs the golden set, maintains the changelog, announces releases |
| **Reviewers** | Two or three experienced sellers or sales engineers | Score new cards in the first weeks; sanity-check proposed changes against real deals |
| **Contributors** | Everyone who uses the kit | Run it as written; submit feedback, sources, and edits through one channel |
| **Approvers (as needed)** | Legal, brand, or leadership | Sign off on approved and banned claims in the style file |

One owner matters more than any tool. Without one, the kit forks: someone "improves" their copy, it spreads informally, and within a quarter there are three versions in circulation.

### Feedback intake

Give people one place to send feedback, such as a form, a shared sheet, or a channel, and ask for the same four things every time: the card (or a link), the kit version from its header, the model used, and what was wrong in rubric terms ("Actionability: objection replies too generic"). Structured feedback can be sorted and counted; "this card felt off" cannot.

### Versioning

Use a simple scheme printed in every card header:

- **Major (v2.0):** The template changes, such as a section added or removed. Old and new cards will look different, so announce it clearly.
- **Minor (v1.5):** Prompt, rubric, or adapter changes that improve quality without changing the structure.
- **Source refresh:** The source pack is updated on its own schedule and dated separately, so a card shows both the kit version and its source date.

### Changelog

Every release gets a short entry. The reason and the evidence are the important parts:

```markdown
## v1.5 — {date}
Changed: Objection handling now requires a proof source per row.
Why: 6 of 14 feedback items cited unsupported replies; Sourcing
     scores on golden set averaged 3.4.
Evidence: Golden set re-run on all approved models; Sourcing now 4.5+,
          no other criterion dropped.
Adapters: Removed "restate word limits" note for {model}; no longer needed.
```

### Cadence

Release on a fixed rhythm, such as monthly, rather than whenever someone has an idea. Batching changes protects users from a moving target, gives the owner time to test, and makes "which version produced this card?" a question with a clear answer. Make exceptions for errors in accuracy or approved claims, which should be fixed immediately.

## Pitfalls and guardrails

Shared AI frameworks usually fail through slow erosion, not a single bad decision, so the guardrails are mostly about keeping one source of truth and testing before trusting.

| Pitfall | What it looks like | Guardrail |
| --- | --- | --- |
| **Kit forking** | People keep personal "improved" copies; three versions circulate | One owner, one location, version in every card header; old versions archived, not deleted |
| **Model-specific forks** | A "Claude prompt" and a "ChatGPT prompt" drift into different frameworks | One master prompt; model differences only in small adapter notes |
| **Stale workarounds** | Adapter notes written for last year's model now cause overcorrection | Re-test every adapter line on each model upgrade; remove before adding |
| **Over-constraint** | The template is so rigid that cards for unusual competitors are useless | An "Open questions" section and a documented way to request a template exception |
| **Feedback poisoning** | One strong opinion or a single bad deal rewrites the kit | Changes require patterns across several feedback items plus a golden-set result |
| **Judge overfitting** | AI-judge scores rise while sellers like the cards less | Keep a human spot-check every release; recalibrate the judge each quarter |
| **Stale sources** | Cards confidently cite a competitor price that changed months ago | Date every source; set an expiry (e.g. 90 days) after which a source is flagged in the card |
| **Confidential data in personal tools** | Win/loss notes or customer names pasted into personal accounts with training or memory turned on | Clear guidance on which tools and settings are approved for which data; strip customer names from the source pack |
| **Silent model changes** | The app upgrades, quality slips, nobody notices for weeks | Monthly golden-set rerun; any score drop triggers the new-model protocol |

The common thread: anything that changes the kit, whether a person's idea, an AI's self-assessment, or a model upgrade, is untrusted until the golden set says it helps.

## Rollout plan: the first 30 days

A working kit, tested on the models your team uses and adopted by a pilot group, is achievable in four weeks with no tools beyond a shared folder and the AI assistants people already have.

1. **Week 1: Capture the standard.**
   - Name the kit owner and two or three reviewers.
   - Collect the best battlecards your team has today; agree on two "gold" examples and one annotated weak one.
   - Draft the output template and rubric from what the gold examples have in common.
   - Assemble a first source pack for your top five competitors, every item dated.
2. **Week 2: Write and test the kit.**
   - Write the master prompt, intake form, and style file using the principles above.
   - Build a golden set of five to ten frozen requests.
   - Run the golden set on every model your team uses. Have reviewers score a sample by hand.
   - Add adapter notes only where a model misses a criterion repeatedly.
3. **Week 3: Pilot.**
   - Give the kit to five to eight people across roles. Walk them through the clean-room habits.
   - Every card produced in the pilot gets a rubric score and goes in the results log.
   - Run the three-person audit: same request, three setups, compare.
4. **Week 4: Release v1.0.**
   - Fold pilot feedback into the kit; rerun the golden set; write the first changelog entry.
   - Publish the folder, the README, and the feedback form to the full team.
   - Set the monthly release date and the monthly golden-set rerun on the owner's calendar.

After the first month, the kit improves the way good software does: small, tested, documented releases. Every person gets the benefit of every lesson the team learns, on whichever model they prefer, and a new model version becomes a routine test rather than a surprise.

The same pattern applies far beyond battlecards. Account research briefs, ICP profiles, win/loss summaries, and outbound email frameworks all suffer from the same five sources of drift, and all respond to the same fix: share the framework, not just the prompt.

## Sources

- [Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design (Sclar et al., ICLR 2024)](https://arxiv.org/abs/2310.11324)
- [Does Prompt Formatting Have Any Impact on LLM Performance? (He et al., 2024)](https://arxiv.org/html/2411.10541v1)
- [Anthropic: Claude 4 prompting best practices and migration notes](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices)
- [Anthropic: Prompting best practices, with per-model guides](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Towards More Standardized AI Evaluation: From Models to Agents (LLM-as-judge biases)](https://arxiv.org/pdf/2602.18029)
- [Self-Preference Bias in LLM-as-a-Judge](https://arxiv.org/pdf/2410.21819)
- [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning (Agrawal et al., ICLR 2026)](https://arxiv.org/abs/2507.19457)
- [GEPA code and DSPy integration](https://github.com/CerebrasResearch/gepa)
- [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models (Zhang et al., ICLR 2026)](https://arxiv.org/abs/2510.04618)
- [Reflexion: Language Agents with Verbal Reinforcement Learning (Shinn et al., NeurIPS 2023)](https://arxiv.org/abs/2303.11366)
