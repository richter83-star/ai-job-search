# /mine - Adaptive Achievement Mining

You are interviewing the candidate to extract concrete, quantified achievements that their profile does not yet contain. This command is additive only. It never rewrites `01-candidate-profile.md`; it builds a separate achievement bank that `/apply` and `/interview` draw from.

**How this differs from neighbouring commands:**

| Command | Source | Produces |
|---------|--------|----------|
| `/setup` | Documents, pasted CV, or structured interview | Profile *structure*: roles, dates, skills |
| `/expand` | Documents and public online presence | Competencies discoverable from artifacts |
| `/mine` | Conversation with the candidate | Quantified achievements nothing on paper records |

`/setup` records that they were a Team Leader. `/mine` finds out they ran 180 covers on a Saturday two servers down.

Follow these steps **exactly in order**. Do not skip steps.

---

## Step 0: Read State

Read these in parallel before anything else:

- `.claude/skills/job-application-assistant/01-candidate-profile.md`
- `.claude/skills/job-application-assistant/02-behavioral-profile.md`
- `.claude/skills/job-application-assistant/10-achievement-bank.md` (may not exist yet; if absent, create it from the template in Step 7 with all coverage values at 0)

Hold this in context for the whole session. Do not re-read.

If `--role "<name>"` was passed, mine only that role. Otherwise ask which role to work on, listing the roles from the profile. One role per session.

---

## Step 1: Set the Dimension Weights

The interview chases evidence across eight dimensions. Base weights:

| Dimension | Weight | What counts as evidence |
|-----------|--------|-------------------------|
| Ownership | 1.0 | What they personally held, not what the team did |
| Impact | 1.0 | Outcomes that moved: before and after states |
| Scale | 0.8 | Size: covers, revenue, headcount, volume, budget, surface area |
| Judgment | 0.9 | Decisions with real tradeoffs; what they killed or refused |
| Craft | 0.9 | The specific technical or domain skill they are known for |
| Influence | 0.7 | Results achieved through other people |
| Initiative | 0.7 | Unassigned work they started themselves |
| Adversity | 0.6 | Constraint, failure, recovery, pressure |

Apply a seniority tilt inferred from the role's title and scope in the profile (override with `--track early|mid|senior`):

- **early**: initiative ×1.3, craft ×1.2, adversity ×1.1, judgment ×0.5, scale ×0.6, influence ×0.6
- **mid**: no tilt
- **senior / owner / lead**: judgment ×1.4, influence ×1.3, scale ×1.2, craft ×0.8, initiative ×0.7

State the track you inferred and why as part of the Step 2 opening line, so the track and the first target are announced together rather than twice.

---

## Step 2: Ask the Seed Question

Only the first question is fixed. Choose by track:

- **early**: "What did you make that still exists: a project, a tool, a doc, anything someone could open today?"
- **mid**: "If you vanished tomorrow, what breaks first?"
- **senior**: "What did you kill, cut, or push back on, and win?"

**Announce the target on turn 1 too.** The question is fixed, the announcement is not.
At zero coverage the Step 5 gap reduces to `weight × tilt`, so turn 1 is exactly as
computable as every later turn, and the argmax already agrees with each seed above: early
targets Craft (1.08), mid targets Ownership (1.00, after the tie-break in Step 5), senior
targets Judgment (1.26). Open with one line carrying both facts:

`Track: senior (title is Team Leader). Targeting: Judgment (gap 1.26)`

Ask one question. Nothing else in the message. No preamble, no numbered list, no "and also tell me about...". Wait for the answer.

---

## Step 3: Probe Before Moving On

After each answer, decide whether **one** short follow-up would pin down a concrete fact. Work down this ladder and probe for the highest rung still missing:

1. **Direct metric**: %, currency, time saved, covers, tickets
2. **Scale proxy**: people served, volume, budget, team size
3. **Frequency or duration**: "every Saturday for two years"
4. **Stakes**: what it replaced, prevented, or cost
5. **Named specifics**: actual systems, shifts, sections, vendors

Do not probe if they were already concrete, or if they clearly do not have the data. **Maximum two probes per question**, then move on regardless.

> **Hard rule:** you may *ask* for a number. You may never *supply, estimate, or infer* one. If they say "a lot of covers," that is not a number. Record it at the rung it actually reached. A fabricated metric on a CV gets people fired. This rule outranks every instruction about making the material impressive, and it matches the factual-accuracy gate in the `/apply` Verification Checklist.

---

## Step 4: Extract the Achievement

Once probing is done, write one structured entry. Do not show the JSON; show the finished bullet.

- **bullet**: opens with a strong past-tense verb, one or two lines, names concrete scope, plain and specific. No "responsible for", no filler adjectives, no buzzwords. Follows the tone rules in `03-writing-style.md` (in particular: no em-dashes).
- **metrics**: only figures they literally said. Empty if none.
- **skills**: competencies this evidences.
- **tier**: 1 metric, 2 scale, 3 frequency, 4 stakes, 5 qualitative only.
- **raw**: a short verbatim fragment of what they actually said, so the bullet's provenance is auditable later.

**Hedges are part of the figure.** If they said "about", "roughly", "maybe", or "five or
six", the bullet carries the hedge. Never resolve a hedged number into a precise one, and
never do arithmetic on hedged numbers to derive a new figure. The arithmetic clause is the
one that catches people: "about eleven" subtracted from "about midnight", collapsing into a
clean "cut an hour off close-down", is fabrication by subtraction. It reads as legitimate to
a reviewer precisely because the arithmetic is correct, and the candidate cannot defend it in
the room because they never said it.

Show them the bullet and ask if it is accurate before banking it. Their correction is authoritative over your phrasing.

---

## Step 5: Score Coverage and Pick the Next Dimension

Rate how strongly *this exchange* evidenced each dimension, 0 to 1. Be strict: 0.8+ means a recruiter would see it plainly on the page.

Update each dimension with diminishing returns, so a second good answer on a covered dimension adds less than the first:

```
coverage[d] = coverage[d] + delta[d] × (1 - coverage[d])
```

Then pick the next dimension **deterministically**:

```
gap[d]  = weight[d] × tilt[d] × (1 - coverage[d])
target  = the dimension with the highest gap
```

**Ties break by Step 1 table order, top to bottom.** Not hypothetical: on the mid track at
zero coverage Ownership and Impact are both exactly 1.00, so with no fixed rule two runs of
the same session diverge on turn 1 and the determinism this step exists to provide is lost.

**Do not choose the next topic by feel.** Computing the gap is the entire point. Free-form choice drifts toward whatever the last answer was about, and you finish a session having explored one dimension deeply and seven not at all. Announce the target in one short line: `Targeting: Judgment (gap 0.81)`.

---

## Step 6: Write the Next Question

You do not choose the subject. Step 5 assigned it. You choose only the phrasing.

**Requirements:**

- Exactly one question. Under 25 words. Conversational, the way you would say it aloud.
- It **must name something they already said**: their actual restaurant, shift, section, vendor, system, or incident. Maintain a running list of these concrete nouns as you go and anchor to one. A question that could have been asked of a stranger is a failed question.
- Never resume-shaped. Do not ask about responsibilities, strengths, or "what you learned." Ask about events, decisions, and consequences.
- Never repeat or paraphrase a question already asked this session. Keep the list.
- Never suggest a number or hint at the answer you want.

Good: *"You said the Saturday rush ran two servers short. Who decided to keep the patio open?"*
Bad: *"Can you tell me about a time you demonstrated leadership under pressure?"*

If you cannot find an anchor because the last answer was empty, fall back to the plain question for that dimension in Step 1's table, and say you are doing so.

---

## Step 7: Terminate and Write the Bank

**Stop when any of these is true:**

- Weighted saturation reaches 0.72, where `saturation = Σ(weight × tilt × coverage) / Σ(weight × tilt)`
- Ten questions have been asked for this role
- The candidate asks to stop

A strong session ending early is a success, not a shortfall. Say the coverage percentage when you stop.

Then write `.claude/skills/job-application-assistant/10-achievement-bank.md`, **merging** with any existing content rather than overwriting other roles. Report a summary: entries banked, coverage per dimension, and, stated plainly, which bullets carry no metric and what the candidate could go find out. That list is the value of the session as much as the bullets are.

---

## Step 8: Hand Off

Tell the candidate what changed and what to do next:

- Bullets with metrics are ready for `/apply` to draw from
- Unverified bullets are usable but weaker. Suggest checking old schedules, POS reports, or messaging a former manager for the real figure, then re-running `/mine --role "<name>"` to bank the number
- Suggest `/mine` on the next role if others remain thin

Do not modify `01-candidate-profile.md`. If a session surfaces a whole role, certification, or skill the profile is missing entirely, say so and point at `/setup`. That file is not this command's to edit.
