# PM quiz option review

A Claude skill for reviewing and writing multiple-choice answer options for the PM training game, so the right answer can only be found by understanding the concept, never by wording, sentence shape, length or pattern.

- `SKILL.md`: the skill itself, with the per-question rules, overall game rules, review procedure, feedback-change flags and examples.
- `evals/`: 16 test cases built from a real review of the game (13 questions with known rule breaks, 3 reference questions that should pass). See `evals/README.md`.

Full review of the questions, with before/after suggestions: https://claude.ai/artifact/EbrgKXhPfbvKQBfD6CF3eV

## Using it

Install the skill in Claude (upload the folder as a skill), then share a screenshot of a question and ask Claude to review its options.

To run the evals with Claude Code, from this folder:

```
claude plugin eval . --scaffold --allow-tools Write,Edit,Bash
```
