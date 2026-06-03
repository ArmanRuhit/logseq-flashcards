---
name: logseq-flashcards
description: Turn teaching notes or study material into interview-focused spaced-repetition flashcards in Logseq format. Reads source files — by default the `teachings/` folder produced by the `teach` skill, or any Markdown notes, docs, or chapter the user points at — and generates questions that mirror what a technical interviewer actually asks — explain-and-why, trade-offs and comparisons, "what happens if" edge cases, contracts and guarantees, and how-would-you-implement, rather than shallow fact recall. Outputs a Logseq-compatible .md file of `#card` blocks (answers as child blocks) plus cloze cards where fill-in-the-blank fits, ready to drop into a Logseq vault. Use whenever someone wants flashcards, interview prep questions, spaced-repetition cards, or "quiz me" material made from notes or teaching files — 'make flashcards from these notes', 'turn my teachings into Logseq cards', 'interview questions from this', 'create spaced repetition cards'.
---

# Logseq Flashcards

Generate **interview-focused** spaced-repetition flashcards, in Logseq format, from teaching notes or study material. The value is in the *questions*: not "what is the equals contract" trivia, but the questions an interviewer drills into — why, when, what-if, and how. Shallow recall cards are the failure mode to avoid.

## Source material

- **Default:** the `teachings/` folder at the project root (produced by the `teach` skill). Its per-unit notes already separate *Concept*, *Why it matters*, *Worked example*, *Challenge*, *Gotchas*, and *Key takeaways* — which map directly onto question types below.
- **Otherwise:** any Markdown notes, documentation, a textbook chapter, or files the user points at. If the source isn't already on disk, read what they provide.
- If pointed at a folder, process every relevant file; produce one flashcard file per subject (or per source file if they're unrelated).

## What makes a question interview-focused

Generate questions across these types — favor the deeper ones, not the first one:

- **Explain & why** — "Explain X and why it works that way." Tests understanding, not memorization.
- **Trade-off / comparison** — "X vs Y — when would you choose each?" "What does X cost you?"
- **What-happens-if / edge case** — "What breaks if you omit Z?" "What happens under concurrent access?" The gotchas in the notes are a goldmine here.
- **Contract / guarantee** — "What invariants must X uphold?" (e.g. equals reflexive/symmetric/transitive). State the rule *and* the consequence of violating it.
- **How-would-you-implement / debug** — "How would you implement X?" "Given this bug, where do you look first?"
- **Follow-up depth** — the second question an interviewer asks after the obvious one ("ok, and why is that O(log n)?").

Map from the source: *Why it matters* → explain-and-why + trade-off cards; *Gotchas* → what-happens-if cards; *Concept/contract* → contract cards (often cloze); *Worked example* → how-would-you-implement cards; *Key takeaways* → the highest-value cards, make sure each becomes one.

## Card design rules

- **One idea per card.** If a question needs a paragraph answer covering three things, split it.
- **Answer like an interviewee would** — concise, structured, leads with the direct answer then the *why*/trade-off. A few sentences; include a short code snippet when it sharpens the point. Not an essay.
- **Mix Q&A and cloze.** Use cloze for crisp facts, definitions, contract clauses, and signatures where fill-in-the-blank recall is the point. Use Q&A `#card` for everything reasoning-based.
- **No trivia.** Skip cards whose answer is a single obvious word with no understanding behind it, unless it's a genuinely must-memorize fact.
- **Calibrate to level** if known (from the teachings or the user): junior → more mechanics and definitions; senior → more trade-offs, design, and failure modes.
- **Tag for review.** Group a subject's cards under a page/heading and a consistent tag (e.g. `#java-oop`) so they can be reviewed as a deck.

## Output

- Write a Logseq-compatible Markdown file, e.g. `<subject>-flashcards.md`. By default place it alongside the source (in or next to `teachings/`); if the user names a Logseq vault path or pages directory, write it there instead.
- Follow `references/logseq-format.md` exactly for card syntax — block-with-`#card` plus indented answer children, cloze syntax, and what **not** to emit.
- After writing, tell the user the file location, the card count, and that it's ready to import or open in Logseq. Offer to adjust difficulty or coverage if they want more or fewer cards.

## Format reference

Before writing output, read `references/logseq-format.md` for the exact Logseq syntax and worked card examples. Logseq's flashcard syntax is stable, but if generating for a non-Logseq target (Anki, Mochi, plain text) or if unsure whether syntax has changed, web-search the current format first.
