# CDA Scale (General Knowledge Explanation Validation)

The CDA Scale validates general knowledge explanations by measuring three critical dimensions of communicated understanding. Explanations must achieve specific pass criteria across all dimensions to be considered fit for the asker.

## Validation Rules

### Pass Criteria
- **Clarity (C)**: >= 4 (minimum threshold for audience comprehension)
- **Depth (D)**: >= 3 (minimum threshold for substantive content)
- **Accuracy (A)**: >= 4 (minimum threshold for factual integrity)
- **Mean Score**: >= 4.00 (overall quality threshold)
- **Precision**: All scores calculated to 2 decimal places (no additional rounding)

### Failure Handling
- **On Failure**: Restart full Explanation workflow (audience-check -> draft -> review -> CDA)
- **Scoring Actor**: Explainer (automated or self-review) with optional human override
- **Mean Calculation**: Arithmetic average of C, D, A dimensions

## Scoring Dimensions

### Clarity — "Can the intended audience follow this?"

**0 — Incomprehensible**
- Broken language, contradictory structure, or unparseable prose; reader cannot extract any meaning

**1 — Opaque**
- Jargon-heavy or assumes expertise the audience does not have; reader is lost within the first paragraph

**2 — Unclear**
- Partially followable but key ideas are muddled, poorly sequenced, or buried; reader can guess at meaning but not confirm it

**3 — Adequate**
- Main idea is clear; some concepts under-explained, transitions abrupt, or structure could be improved

**4 — Clear**
- Well-structured, accessible language; concepts flow logically; reader follows without re-reading

**5 — Excellent**
- Effortlessly clear; uses analogy, example, or progression that "clicks"; reader could re-explain it to someone else

**Scoring cues:**
- Match audience: an expert-level explanation to a beginner is not "clear" even if precise
- A reader needing to re-read paragraphs to follow drops below 4
- Memorable structure (analogy, example, progression) typically pushes to 5

### Depth — "Does it cover the right amount of detail?"

**0 — Empty**
- Non-answer; deflects the question without engaging the topic

**1 — Trivial**
- Restates the question or gives a one-line definition with no real content

**2 — Surface**
- Covers only the most obvious points; misses important concepts the audience would likely care about

**3 — Adequate**
- Core concepts present; some notable gaps or missed nuance, but the asker leaves with a working mental model

**4 — Thorough**
- Key concepts and meaningful nuance covered at the right level for the audience; no major omissions

**5 — Optimal**
- Exactly the right depth — comprehensive without padding; no obvious follow-up question left unaddressed

**Scoring cues:**
- "Right amount" is audience-relative — a 5-sentence answer can score 5 if that's what the asker needed
- Padding, repetition, or tangents push down toward 3
- Content the audience didn't need but had to read drops the score, just like missing content

### Accuracy — "Is the information factually correct?"

**0 — Fabricated**
- Hallucinated facts, invented sources, or claims that contradict established knowledge

**1 — Wrong**
- Contains significant factual errors that would mislead the reader on the core topic

**2 — Flawed**
- Mostly correct but includes notable errors or simplifications that misrepresent how the topic actually works

**3 — Mostly accurate**
- Correct at a high level; minor inaccuracies or imprecisions that don't materially mislead

**4 — Accurate**
- Factually sound; simplifications are fair and explicitly bounded; no misleading claims

**5 — Verified**
- Accurate, nuanced, and honest about edge cases, contested points, or limits of current knowledge

**Scoring cues:**
- Misleading simplification is an accuracy failure, not a depth failure
- Acknowledging uncertainty where it exists pushes toward 5; false confidence drops the score
- A "lie-to-children" simplification can still score 4 if it's accurate within its stated frame

## Quick Examples

**Clarity 5**: Explains recursion using a Russian doll analogy that a 12-year-old immediately grasps and can re-state

**Depth 5**: Explains photosynthesis to a curious adult — covers light-dependent and light-independent reactions, names ATP/NADPH, no padding, no missing pieces

**Accuracy 5**: Explains "what is consciousness" by surveying leading theories, flags genuine scientific disagreement, distinguishes empirical from philosophical claims

## Scoring Format

```
C: [score]  D: [score]  A: [score]  Mean: [X.XX]  --> [PASS/FAIL]
```

**Pass Example:**
```
C: 5  D: 4  A: 5  Mean: 4.67  --> PASS
```

**Fail Example:**
```
C: 5  D: 2  A: 5  Mean: 4.00  --> FAIL (D < 3)  (Restart)
```