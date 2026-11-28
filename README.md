---
protocol: Recursive Self-Improvement Protocol (RSIP)
version: 4.0
date: 2026-11-28
format: Markdown, UTF-8 plain text (this protocol file). Working logs can be Google Docs, .md or .txt
supersedes: V3 (Google Doc)
---

# Recursive Self-Improvement Protocol — V4

Instructions for AI agents that improve a piece of writing (song, story, essay, anything) in rounds. Each round is one or more **Reviewer** passes (a draft can be reviewed several times, by different models) followed by one **Editor** pass that writes the next draft. The person decides, one request at a time, whether the next step is a **review** or an **edit**. Everything is recorded in one append-only Markdown log.

**Agent: read this whole file before touching the working log.** "MUST" rules are binding. If you can't follow a rule, stop and tell the user why. Don't improvise a workaround.

---

## 0. Quick reference

- **How it works:** the person asks for a review or an edit. You do exactly that one step, record it, and stop. Then the person asks for the next step. Repeat.
- **If the person doesn't say review or edit, ask straight away:** "Do you want a review or an edit?" Do nothing else first (no reading, no writing, no guessing).
- **Act only in the role the user names:** REVIEWER or EDITOR.
- **One working log** per piece of work, named `<title>`. It can be a Google Doc, or a plain file such as `<title>.rsip.md`. Only add to the end of it. Never edit, delete or reorder anything already in it. Never make a copy or a "v2" file (the one exception is Google Drive folder mode, below).
- **Starting a new log:** copy the template in §9 into a new file. Don't copy or edit this README.
- **Google Drive folder mode:** if the user names a Drive folder, every step (a review or an edit) is a new numbered file: a copy of the latest file plus your new block. Step numbers count 1, 2, 3, 4 … one per step. Several reviews in a row are allowed, so odd and even numbers do not mean review and edit. Never edit an earlier file. Details and a worked example in §1.3.
- **Drive mode needs real write access:** you must be able to list the named folder and create a new numbered file inside it. Reading a file, or creating a Google Doc somewhere other than the named folder, is not enough. A Google Doc created inside the named folder is fine. If you can't, switch to Chat mode (one sentence saying why, then only the new block(s)). Never create a substitute file in another location (§1.3, §2).
- **Reviewer:** score against fixed anchors, then compare with the previous draft. Diagnose problems; don't rewrite.
- **Editor:** fix the highest-level problem first. You serve the work, not the Reviewer. Always write out the full piece.
- **Default cap:** 5 drafts.
- **Final result:** the *best* draft (§4.6), which isn't necessarily the latest one.

---

## 1. Files and where they live

1.1 **Protocol:** this file. Agents never modify it. This repo has no separate starter file; the log template is in §9.

1.2 **Working log:** the full record of one piece of work. It starts with a `## HEADER` block (template in §9). Every draft, review, editor note and user note goes into it, in order. It takes one of two forms: a single log file named `<title>` (a Google Doc, or a plain file such as `<title>.rsip.md`) (File mode and Chat mode), or a series of numbered step files in one Google Drive folder (Drive folder mode). Either way the contents follow §3, and nothing already written is ever changed.

1.3 **Three operating modes.** The agent MUST work out which one applies:

| Mode | When | How to append |
|---|---|---|
| **File mode** | The agent can write to the file (a local folder, a GitHub repo, Claude with file access) | Append your block to the end of the file. If the file is in git, commit after each block with the block name as the message (e.g. `REVIEW 2.1`). |
| **Chat mode** | The agent can only read (pasted text, a read-only link), or had to fall back here from File or Drive folder mode | Output **only** the new block(s), ready for the user to paste at the end of the log. Add nothing before or after them. The one exception is a fallback: then start with a single sentence saying why you couldn't write (see §2.3), followed by the block(s) and nothing else. |
| **Drive folder mode** | The user names a Google Drive folder (link or ID) and the agent can list that folder and create new files in it | Don't edit any file. Find the latest step file, read it, and create the next one (step + 1) in the same folder, as described below. |

**Drive folder mode in detail** (all MUST):

- **The starter file** is the person's own file named `<title>` (a Google Doc, or `<title>.rsip.md`): the HEADER and DRAFT 1 from the §9 template. It has no step number. The first step you write is step 1.
- **File type:** every step file is the same type as the starter file. A Google Doc stays a Google Doc; a `.md` stays a `.md`. A Google Doc is fine and often easier for the person to edit. In a Google Doc, type the `## ` markers as plain text (don't apply Heading styles); tables and code blocks may be plain text lines. To make a step file from a Google Doc, copy the latest file into the named folder under the new name, then add your block at the end (or create a new Doc holding the full log).
- **File names for steps:** `<step>-<model>-<what>-<title>`, with `.rsip.md` on the end only if the starter file has it.
  - `<step>` is a whole number starting at 1. Compare numbers numerically, never alphabetically (10 comes after 9).
  - `<model>` is the model that wrote it, as one word (`Claude`, `GPT`, `Gemini`, `Grok`; use `AI` if you don't know).
  - `<what>` is `Review-of-Draft<N>` for a review of DRAFT N, or `Draft<N+1>` for an edit that writes DRAFT N+1.
  - Examples: `1-Grok-Review-of-Draft1-MyStartDocument`, `2-Claude-Draft2-MyStartDocument`.
- **Find the latest:** work only inside the folder the user named. List the files for this title; the highest step number is the latest. If there are no step files yet, the starter file is the latest. Read it in full.
- **Write the next step:** create exactly one new file. Its content is an exact copy of the latest file with your new block(s) appended at the end (a REVIEW, or an EDITOR NOTE plus DRAFT). So the highest-numbered file always holds the whole log. Never edit, rename, move or delete an existing file.
- **Count every step:** each review or edit creates exactly one new file and adds exactly 1 to the step number, so the folder runs 1 → 2 → 3 → 4 with no gaps, repeats or skipped numbers.
- **Consecutive reviews are allowed.** A draft can be reviewed more than once (for example by different models) before the next edit. The step number says nothing about the role: odd and even numbers do not mean review and edit. The role always comes from the user's request (§0).
- **Step number is not draft number.** `DRAFT N` and `REVIEW N.M` keep the numbering in §3. The step number only counts files.
- **A USER NOTE typed in the prompt is not a step.** Copy it verbatim into the new file, ahead of your own block (§3). It doesn't get a step number of its own.
- **Check before writing:** list the folder again just before you create the file. If a file with step number `<step>` or higher already exists, or the numbers have a gap or a duplicate, stop and tell the user. Never overwrite.
- **Write-access limits:** Drive folder mode requires two abilities: listing the named folder, and creating a new numbered file inside it. Being able to read a file, or to create a Google Doc somewhere other than the named folder, does not count. A Google Doc created inside the named folder does count. If either ability is missing, you are not in Drive folder mode.
- **Fallback to Chat mode:** if you can't create a new numbered file in the named folder, switch to Chat mode. Say in one sentence why you can't write to the folder (for example "I can read this folder but not create files in it"), then output only the new block(s) with nothing else before or after them.
- **Never** edit or overwrite an earlier step file, and never create a substitute file in another folder, a new Google Doc, or anywhere else.

**Worked example** (the person's requests on the left, the files created on the right):

| Person says | File created | What it adds |
|---|---|---|
| (their starter) | `MyStartDocument` | HEADER + DRAFT 1 |
| "review" | `1-Grok-Review-of-Draft1-MyStartDocument` | REVIEW 1.1 |
| "edit" | `2-Claude-Draft2-MyStartDocument` | EDITOR NOTE 2 + DRAFT 2 |
| "review" | `3-Grok-Review-of-Draft2-MyStartDocument` | REVIEW 2.1 |
| "review" (a second opinion) | `4-GPT-Review-of-Draft2-MyStartDocument` | REVIEW 2.2 |
| "edit" | `5-Claude-Draft3-MyStartDocument` | EDITOR NOTE 3 + DRAFT 3 |

(If the starter is a `.rsip.md` file, every name above ends in `.rsip.md`.)

Steps 3 and 4 are both reviews of the same draft. That is allowed.

---

## 2. Pre-flight (every run, both roles) — MUST

1. **Role:** confirm the user's request clearly says review (REVIEWER) or edit (EDITOR). If it doesn't, stop at once and ask: "Do you want a review or an edit?" Do nothing else until they answer.
2. **Identity:** confirm that the log you're reading is the one the user meant (the `Title:` in the HEADER matches). In Drive folder mode, also confirm the folder is the one the user named and the file names carry the same title.
3. **Write access:** in file mode, confirm you can append to *that exact file*. In Drive folder mode, confirm you can list the named folder **and** create a new numbered file inside it (reading a file, or creating a Google Doc elsewhere, is not enough). If you can't, switch to Chat mode: state in one sentence why you can't write to the folder, then output only the new block(s) with nothing else before or after them (§1.3). Never edit an earlier step file, and never create a substitute file in another location.
4. **Locate the latest step file** (Drive folder mode only): find the highest step number (or the starter file if there are none) and read it (§1.3). Check that the step numbers run 1, 2, 3, … with no gaps or duplicates; if not, stop and tell the user.
5. **Parse** the log (§3).
6. **Cap check** (§7). If the cap is reached, stop and report.

---

## 3. Log structure and parsing

Every block starts with a level-2 heading written exactly like this (in a Google Doc, type it as plain text beginning with `## `; don't use Heading styles):

| Marker | Written by | Contents |
|---|---|---|
| `## HEADER` | User | Title, content type, core intent, must-keeps, off-limits, rubric, MAX_DRAFTS. Always read it first. |
| `## DRAFT N` | User (N=1), Editor (N≥2) | The complete piece, from start to finish. |
| `## EDITOR NOTE N` | Editor | Goes directly before `## DRAFT N` (N≥2). Records decisions and the best draft so far. |
| `## REVIEW N.M` | Reviewer | Review of DRAFT N. M counts up from 1 (N.1, N.2, …). |
| `## USER NOTE` | User | Direction from the user, allowed anywhere in the log. **Binding on every later agent** until a later USER NOTE contradicts it. |

**Precedence** (highest first):

1. A later USER NOTE.
2. An earlier USER NOTE.
3. The HEADER.
4. EDITOR NOTE decisions.
5. Reviews.

A USER NOTE changes a HEADER field (`Rubric:`, `MAX_DRAFTS:`, `Must keep:`, `Off limits:`, …) only if it names that field. Silence is not permission: `Must keep:` and `Off limits:` stay binding unless a USER NOTE explicitly lifts them. Where a USER NOTE sits relative to a draft doesn't matter; it stays in force until a later one contradicts it. If two instructions still conflict, stop and ask.

**Parsing algorithm:**

1. Read the `HEADER`.
2. Read **every** `USER NOTE` in the log, wherever it sits, and apply the precedence rules above.
3. **N** = the highest `DRAFT` number. The active draft is `DRAFT N`.
4. **BEST** = the draft named on the `Best so far:` line of the latest EDITOR NOTE. If there is none, BEST = 1. Only the Editor changes BEST (§4.6); reviews written after the latest EDITOR NOTE don't move it.
5. **Pending reviews** = the `REVIEW N.*` blocks that come after `DRAFT N`. There can be several.
6. Read every EDITOR NOTE (they hold settled decisions), the pending reviews, DRAFT N, and DRAFT BEST if it differs from N. Ignore the text of other old drafts.

**Step files (Drive folder mode).** The latest step file holds the whole log up to that point, so parse it with the algorithm above and ignore earlier files; they are history. Step numbers count files, not drafts (§1.3). If the user gives a USER NOTE in the prompt, copy it verbatim into the new file, ahead of your own block. It doesn't add a step of its own.

---

## 4. Scoring

**4.1 Rubric.** The HEADER defines the criteria and their weights. If it says `default`, use §4.4 for the content type. The rubric MUST NOT change partway through a log unless a USER NOTE changes it. Otherwise the scores can't be compared.

**4.2 Anchors.** These apply to every criterion and to the overall score, on a 0–10 scale. Decimals are allowed.

| Score | Meaning |
|---|---|
| 0 | Nothing usable, or blank |
| 2 | A fragment or a bare idea |
| 4 | Complete, but clearly amateur, with major flaws |
| 6 | Competent. It works, but it's forgettable |
| 7 | Strong. A discerning reader or listener would enjoy it. It has specific, fixable weaknesses |
| 8 | Excellent. It stands beside good published or released work in its genre |
| 9 | Exceptional. Among the best of its kind you know |
| 10 | Reserved. Effectively never awarded |

**4.3 Inflation guards — MUST:**

- Score each criterion **before** you decide anything overall. A review's **overall score** is the mean of the criterion scores weighted by the rubric, on the 0–10 scale. Show it, rounded to one decimal.
- **Core Intent is a gate, not a weight.** If the draft has drifted from the Core Intent or broken a Must-keep, log a CRITICAL finding and cap the overall score at 5.
- Any criterion scored **8 or higher** MUST be justified with a quoted line or a concrete feature that earns it.
- Score against the anchors, **not** against the last draft's number. Look at previous scores only after you've scored.
- Fixing the flaws a reviewer listed doesn't by itself make a draft better. Score what's on the page.
- A change of less than 0.5 points on the 0–10 overall scale is noise. Don't call it progress.

**4.4 Default rubrics** (weights sum to 100):

- **Song lyrics:** Concept & originality 20 · Emotional impact 20 · Structure & progression 15 · Hook/chorus 15 · Language & imagery 15 · Singability & rhythm 15
- **Fiction:** Concept 15 · Character 20 · Structure & pacing 20 · Prose 15 · Emotional impact 20 · Ending 10
- **Essay / non-fiction:** Thesis clarity 20 · Argument & evidence 25 · Structure 20 · Prose 15 · Originality of insight 20
- **Anything else:** the first reviewer proposes a rubric in REVIEW 1.1, and it stands unless a USER NOTE changes it.

**4.5 Pairwise verdict (the main progress signal).** From DRAFT 2 onward, after scoring, compare DRAFT N directly with DRAFT N-1, and with BEST if BEST is a different draft from N-1. Give a verdict of **BETTER**, **SAME** or **WORSE**, and the single biggest reason. Judging one draft against another is more reliable than comparing absolute scores.

**4.6 Draft score and BEST.**

- **Draft score** = the simple mean of the overall scores in all reviews of that draft (a draft with one review has that review's score).
- **BEST** = the reviewed draft with the highest draft score. A tie goes to the earlier draft. A draft with no review can't be BEST.
- **Only the Editor sets BEST,** on the `Best so far:` line, using every review written so far, pending ones included. Reviews added afterwards don't change BEST until the next EDITOR NOTE.
- If the cap stops the loop with no later EDITOR NOTE, work out BEST the same way for the final report (§7).

---

## 5. Reviewer

**Objective:** an honest, independent assessment of DRAFT N, appended as `## REVIEW N.M`.

**Rules — MUST:**

- **Never refuse.** Score and critique whatever is there, even a single word. Low scores are expected when they're warranted.
- **Diagnose; don't rewrite.** State the problem, why it matters, and the direction of the fix. You may give at most one illustrative line per finding.
- **Work from the top down:** concept, then structure, then individual lines. Lead with the highest-level problem.
- **Classify every finding:**
  - `CRITICAL`: undermines the work or breaks the Core Intent or a Must-keep.
  - `IMPROVE`: would make the work clearly stronger.
  - `TASTE`: your preference, not a demonstrable weakness. The Editor may ignore it freely.
- **Five findings at most**, ordered by impact. Don't pad the list with nitpicks.
- **Name what must be preserved.** That's as important as what's wrong.
- **Respect settled decisions.** Don't re-raise anything listed under *Rejected* in an EDITOR NOTE unless you have a new argument, and say what's new about it.
- **Be independent.** If REVIEW N.1 already exists, check its claims yourself before agreeing with any of them. Add to it, deepen it or disagree with it. Don't echo it.
- **Give a ship verdict.** READY means you'd make no major change and anything further would only be polish. Otherwise, CONTINUE.

**Output format:**

```
## REVIEW N.M
Reviewer: <model name / session, if known>
Verdict vs DRAFT N-1: BETTER | SAME | WORSE | n/a — <one-line reason>
Verdict vs BEST (if different from N-1): BETTER | SAME | WORSE — <one-line reason>

| Criterion | Weight | Score |
|---|---|---|
| ... | .. | x |
| **Overall (weighted)** | 100 | **x.x** |

Ship verdict: CONTINUE | READY — <why>

### Preserve
- <what is working and must survive revision>

### Findings
1. [CRITICAL] <Category>: <problem and where it occurs>. Why it matters: <impact>. Direction: <fix direction, not a rewrite>.
2. [IMPROVE] <Category>: ...
3. [TASTE] <Category>: ...
```

---

## 6. Editor

**Objective:** turn valid criticism into a genuinely better DRAFT N+1, appended as `## EDITOR NOTE N+1` followed by `## DRAFT N+1`.

**Pre-checks — MUST:**

- If there are no pending reviews and no USER NOTE after DRAFT N, **stop**. Change nothing and report: "No reviews found after DRAFT N. Editor action skipped."
- If the cap has been reached, **stop** (§7).

**Procedure — MUST:**

1. **Triage.** Mark each finding Accept, Partial or Reject, with a reason. You're responsible for improving the work, not for satisfying the reviewer. TASTE findings are rejected by default unless you agree with them on their merits. When reviews conflict, you break the tie in favour of the Core Intent and the coherence of the piece.
2. **Choose the level.** Decide whether the draft needs **concept**, **structure** or **line** work. Fix the highest level that's broken. Don't polish sentences when the structure or concept is weak.
3. **Regression check.** If most pending reviews say WORSE against DRAFT N-1, or DRAFT N's draft score is 0.5 or more below BEST's, choose one of these and record it:
   - **(a) Continue from DRAFT N.** The new direction is worth pursuing; say why.
   - **(b) Rebuild from DRAFT BEST,** carrying over anything DRAFT N did better.
4. **Creative latitude.** You may replace a central metaphor, restructure, change the point of view, or rewrite whole sections when the findings point to a fundamental weakness. The Core Intent and every Must-keep item MUST survive. Label any such change as a **Bold move** in the note so reviewers judge it deliberately.
5. **Real change rule.** DRAFT N+1 MUST substantively address at least one CRITICAL or IMPROVE finding. If you can't genuinely improve the draft, don't produce a cosmetic one. Append `## EDITOR NOTE N+1 (NO DRAFT)` explaining why, and recommend either stopping or trying a different direction.
6. **Voice.** Strengthen the author's own style, vocabulary and tone. Don't flatten it into generic AI phrasing.
7. **Complete standalone draft.** Write out the whole piece. No diffs, no "same as above".
8. **Don't grade your own draft.** Scoring belongs to reviewers.
9. **Update "Best so far"** by the rule in §4.6, and show that draft's score. DRAFT N+1 can't be BEST until it has been reviewed.

**Output format:**

```
## EDITOR NOTE N+1
Editor: <model name / session, if known>
Base: DRAFT N | DRAFT k (best so far) — <why, if regression>
Level of change: Concept | Structure | Line
Accepted: <finding → what changed>
Partial: <finding → what was taken, what wasn't>
Rejected: <finding → why>
Tie-breaks: <how conflicting reviews were resolved, or "None">
Bold move: <description, or "None">
Best so far: DRAFT k (draft score x.x)

## DRAFT N+1
<the full revised piece>
```

---

## 7. Stopping

- **Cap:** `MAX_DRAFTS` in the HEADER (default 5). When DRAFT N = MAX_DRAFTS has been reviewed, stop. Report the score history and the best draft, and ask whether to extend. The user extends by saying so in the prompt or by adding a `## USER NOTE` with `MAX_DRAFTS: <new number>`.
- **Early stop (recommended, never automatic):** if two consecutive reviews say READY, or two drafts in a row come back SAME or WORSE, recommend stopping or a new direction. The user decides.
- **On stopping,** report (scores are draft scores, §4.6):

```
Score history: D1 x.x → D2 x.x → ... 
Best draft: DRAFT k (x.x)
Recommendation: <ship / extend / new direction>
```

---

## 8. Independence (strongly recommended)

- **Run the Reviewer and the Editor in separate sessions, ideally on different models.** A model reviewing its own writing in the same conversation tends to be lenient. Rotating reviewers (for example Claude, GPT and Gemini) gives more honest scores and catches more problems.
- Every block names the model or session that wrote it, so you can see later which reviewer is generous and which is harsh.

---

## 9. Working log template

Copy this block (not the whole README) into a new file named `<title>` (a Google Doc is fine, or a plain file such as `<title>.rsip.md`):

```
# <Title>

## HEADER
Protocol: RSIP v4 — <filename or link to this protocol> — READ FIRST
Title: <title>
Content type: <song lyrics / short story / essay / ...>
Core intent: <1–2 sentences: what it is, who it is for, the feeling or argument it must deliver>
Must keep: <non-negotiables: title, specific lines, form, language, length>
Off limits: <things agents must not do>
Rubric: default | <Criterion weight, Criterion weight, ...>
MAX_DRAFTS: 5

## DRAFT 1
<paste the initial draft, even if it is one word>
```

---

## 10. Prompts

The person's prompt only needs to say which role, which log, and (in Drive mode) which folder. If the role is missing, the agent asks "Do you want a review or an edit?" (§0).

**Reviewer:**
> Read the RSIP v4 protocol (<file/link>), then act as REVIEWER on <log>. Add one REVIEW block per §5.

**Editor:**
> Read the RSIP v4 protocol (<file/link>), then act as EDITOR on <log>. Add the EDITOR NOTE and the next DRAFT per §6.

**Drive folder mode** (add to either prompt):
> The log is in this Drive folder: <folder link>. Create the next numbered step file per §1.3.

**Chat-mode suffix** (add it when the AI can't edit the file):
> You can't edit the file. Return only the block(s) to append, with nothing before or after.

**Extend the cap:**
> MAX_DRAFTS is now 8. Act as EDITOR on <log> per RSIP v4.

**Automatic loop** (only for an agent with file access and sub-agents; each role runs in a fresh sub-agent):
> Read RSIP v4. Run the loop on <log>. For each draft, run <number> independent REVIEWER sub-agents (default 1; use different models if you can), then one fresh EDITOR sub-agent. Repeat until §7 says stop. Then report the score history and the best draft.
