# Logseq flashcard format

Exact output syntax. Logseq reads Markdown where indentation = block nesting (each `-` is a block).

## Q&A card

A block becomes a card by ending it with `#card`. The **child blocks** (indented one level under it) are the answer, revealed on flip.

```markdown
- Why must `equals` and `hashCode` be overridden together? #card
  - Because the contract requires that equal objects return equal hash codes. Override `equals` alone and two "equal" objects can land in different hash buckets, so a `HashMap`/`HashSet` lookup fails to find a key it logically contains.
  - Rule of thumb: any time you override one, override the other.
```

- The question is the front; everything indented under it is the back.
- Answers may span multiple child bullets, and may contain code blocks:

```markdown
- How would you implement a correct `hashCode` for a value class? #card
  - Combine the significant fields (the same ones `equals` compares) with a prime multiplier so field order matters:
  - ```java
    @Override public int hashCode() {
        return Objects.hash(areaCode, prefix, lineNum);
    }
    ```
  - Only include fields used in `equals`; including others breaks the contract.
```

## Cloze card

For fill-in-the-blank recall. Wrap the hidden part in `{{cloze ...}}`. The front shows a blank; the back reveals it. A cloze block still needs `#card`.

```markdown
- The `equals` contract requires it to be reflexive, {{cloze symmetric}}, {{cloze transitive}}, and consistent. #card
- A walking skeleton is the {{cloze thinnest end-to-end path that runs}}, built before any feature slices. #card
```

Use cloze for definitions, contract clauses, signatures, fixed lists — not for reasoning questions.

## Grouping into a deck

Put a subject's cards under a page-level heading and tag them so they review as one deck:

```markdown
- ## Java OOP — interview deck #java-oop
  - Why must `equals` and `hashCode` be overridden together? #card
    - ...
  - What does "prefer composition over inheritance" protect you from? #card
    - ...
```

The shared tag (`#java-oop`) lets Logseq's flashcard view filter to just this deck.

## Do NOT emit

- **`card-` properties** (`card-last-interval`, `card-repeats`, `card-ease-factor`, `card-next-schedule`, etc.) — Logseq writes and manages these itself when the user reviews. Generating them corrupts scheduling. Output only the question, `#card`, and the answer children.
- Anki-specific syntax (`{{c1::...}}`, `#flashcard`) — those are a different tool. Logseq cloze is `{{cloze ...}}` and the tag is `#card`.
- HTML or front-matter wrappers — plain Markdown bullets only.

## Quick checklist before writing

- Every card front ends with `#card`.
- Every answer is indented exactly one level under its question.
- Cloze uses `{{cloze ...}}`, nothing else.
- No `card-` metadata anywhere.
- Code blocks inside answers are fenced and indented under the card.