# Evals for pm-quiz-option-review

16 test cases built from a real review session of the PM training game.

- 13 `flags-*` cases: original questions with known rule breaks. Graders check that the reviewer catches the expected breaks, keeps correct answers intact, and flags feedback impact.
- 3 `passes-*` cases: reference questions judged strong. Graders check that the reviewer does NOT invent required fixes (guards against over-flagging).

Each case has the question screenshot in `files/question.png`. Some prompts add game context (e.g. another question shares the title) so overall rules can be tested.

Labels reflect one reviewer's judgment; have a second person check them before treating them as ground truth.

Run with Claude Code (real, billed runs), from the skill folder:
`claude plugin eval . --scaffold --allow-tools Write,Edit,Bash`
