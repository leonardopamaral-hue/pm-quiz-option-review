---
name: "pm-quiz-option-review"
description: "Review or write multiple-choice options for the PM training game so wrong answers can't be spotted by wording, structure or length; flags rule breaks and feedback changes."
---

# PM quiz option review

Use this when reviewing a question from the PM training game (usually a screenshot with a scenario, options and sometimes the result/feedback screen), or when drafting new options. The goal: a player should only find the right answer by understanding the concept, never by wording, shape, length or pattern.

Write suggested option texts in English, matching the game's style. Keep each option within about ±3 words of the original and of the other options.

## Per-question rules

1. **No telling words.** Remove words that signal shallow or narrow thinking in distractors: "straight", "only", "just", "happens to", "seem fine", "hype", "even if only". Exception: when the word is the lure's own persuasive voice and the option still reads as a smart position.
2. **Plausible reasoning.** Every wrong option should sound like a position a smart person would defend in a real meeting: give it data from the scenario, a metric, a method, a time window or a benchmark. Misused technical terms make strong lures ("statistically significant" on a non-random group, "competitive benchmarking", a 10% target that is really the minimum detectable effect).
3. **Flaw intact.** Edits make a distractor more convincing without fixing what makes it wrong. Never borrow the right answer's key move (e.g. if the right answer sizes jobs in data, no distractor gets "size in data").
4. **Structural parity.** All options follow the same sentence pattern. If distractors use "cost, but benefit", the right answer does too, with a real downside. No option alone opens with a method label ("A/B test it:") or alone uses a colon/semicolon list.
5. **Plan depth parity.** When the right answer is a sequence of steps, every option is a plan of similar depth (about the same number of steps and words).
6. **Distinct decisions.** No two options lead to the same action (e.g. "stop and keep" vs. "ship it"; "interview" vs. "survey" asking preference). Otherwise both can be ruled out together. Graded pairs (best vs. partial credit, e.g. cheap test vs. expensive test) are allowed when intentional.

Also watch **rigor vocabulary**: if the right answer is the only option with technical terms, give distractors their own (misused) terms, unless the term is the very concept being tested (e.g. "marginal CAC", "ARPU").

## Overall game rules (check across the full question set)

1. **No golden mean.** Vary whether the right answer is the bold, conservative or moderate option. Flag questions where it is the middle one (including by scope: cosmetic / focused / huge). Fix inside a question only if it doesn't change the design, e.g. replace a cautious extreme with a move on a different axis.
2. **Unique titles and prompts.** Questions sharing a title/prompt become a template; if their right answers share a position, players answer by pattern.
3. **Testing is not a tell.** "Pick the test" shouldn't be a reliable shortcut. When the right answer is a test, give at least one distractor a flawed test (wrong metric, wrong group, before/after, too slow). Include some questions where the right answer commits without testing because the data already explains things (model: the Simpson's paradox question).

## Review procedure

1. Identify the correct answer(s) and the concept being tested (from the feedback screen if shown).
2. Check each per-question rule in order; note which option breaks it and why.
3. Check the overall rules, using what is known about the rest of the game.
4. Propose rewrites only for options that break rules. For each: new text, word count, and why it is still wrong.
5. Classify each suggestion:
   - **Major**: changes an option's meaning, adds a new option, or touches the correct answer.
   - **Minor**: keeps meaning (wording, shape, removing a label); feedback should still fit.
6. Flag feedback impact:
   - **Rewrite needed**: new option, or feedback quotes changed wording. Draft the new explanation if the result screen is visible.
   - **Check needed**: option changed; feedback may quote old wording.
   - **Light check**: meaning kept; only if feedback quotes the old phrase.
   - Always mention checking resource effects (cash, trust, tech debt) on flagged screens.
7. If the question passes, say so and say why. Don't invent problems in good questions.

Present the result as: rule-by-rule check, a table (current / suggested / word count), why each changed option is still wrong, feedback flag, overall-rule alerts.

## Writing tips

- For each distractor ask: who would argue this in a real meeting, and what number from the scenario would they cite?
- Prefer feedback that explains the concept each option gets wrong, not quoting the option's exact words, so options can be tuned later without rewriting feedback.
- In dilemma questions (two right answers), make sure the right answers don't share a template or both carry safeguards the distractors lack.

## Examples

- Telling word: "Go straight to a 50/50 A/B test…" → "Run a 50/50 A/B test…"
- Structural parity: right answer had no "but" while both distractors did → "Variant A: the native share sheet with a link — the invite is a generic link, but it takes three days and brings invite data this sprint."
- Distinct decisions: "Stop the test and keep the new paywall" duplicated "Ship it" → "Keep the test running and ship as soon as p stays below 0.05 for three consecutive daily checks." (still peeking)
- Plausible reasoning: "one in five buys" (napkin) → "discounting intent by the usual 80% stated-vs-actual gap still gives about $20k." (still ignores the app's own behavior data)
- Testing is not a tell: "Stop buying traffic there" → "Cut paid traffic there by half for a month and compare revenue…" (still judges by conversion, not ARPU)