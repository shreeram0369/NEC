# Learning through mistakes: feedback update

Updated 24 September 2026. App version: 2026.09.24.3.

## What changed

Every one of the 512 existing questions now has a short lesson after a wrong
answer. The lesson includes:

- A separately written explanation for the selected wrong option. All 1,536
  distractors are covered, with their exact option text checked during the build.
- An ordered walkthrough of the idea or calculation. There are 1,061 steps
  across the bank, including intermediate values and small algorithm traces.
- The existing explanation of the correct answer and question-specific revision tip.
- A memory aid and an exam cue. The bank has 60 topic associations plus 89
  question-specific pairs, including every electrical question. Broader memory
  aids are explicitly labeled “this topic.”
- An expandable comparison explaining the remaining wrong options.
- A “Write my takeaway” shortcut to the question's existing saved revision note.

Correct answers keep concise feedback, with the full lesson available in an
expandable section. Wrong answers reveal the lesson immediately. Focus moves to
the beginning of the feedback, so a long explanation does not skip its first steps.

## Accuracy and preservation

The original question IDs, correct option IDs, option text, answer keys, priority
flags, stems, explanations and revision tips are unchanged from the pre-update
HTML. New feedback is attached to stable option IDs rather than shuffled letters.
The build rejects missing distractors, mismatched option text or changed answer IDs.

The added explanations distinguish assumptions such as ideal circuit models,
line versus phase quantities, total versus extra memory-access time, stated queue
conventions, C11/C++17 rules, and repeatable cash-flow alternatives. Worked examples
include unit conversions, intermediate calculations, and small execution traces.
The selected NEC legal facts were cross-checked against the downloaded official
texts and the current [NEC Acts and Regulations index](https://nec.gov.np/page/act-regulations).
The [official Regulations PDF](https://nec.gov.np/uploads/root/1763715677170_Nepal%20Engineering%20Council%20Regulations,%202057%20(2001)%20with%20third%20amendment%202080%20(2023).pdf)
provides the wording of the selected conduct and registration-record duties.

## Checks completed

- Re-ran the existing content checks associated with 155 distinct questions,
  including representative compiled C11/C++17 and SQL examples.
- Added 56 independent checks of worked intermediate values and traces, including
  circuit calculations, cache fields, FIFO, round robin, Bayes and economics.
- Checked all 1,278 distinct mathematical expressions using strict KaTeX parsing.
  The renderer and fonts remain bundled locally for offline use.
- Submitted all 2,048 choices through the actual quiz UI. Every choice produced
  the expected grading, selected-option explanation, steps, memory aid, exam cue,
  correct-answer reasoning and revision tip where applicable.
- Rechecked all 24 option permutations per question: 49,152 choice-level checks.
- Checked answer locking, duplicate-submission protection, expandable comparisons,
  correct-answer walkthroughs and the revision-note shortcut.
- Checked all 512 wrong-answer lessons with the other options expanded at 320,
  390, 768 and 1440 CSS pixels wide. No page or feedback-container overflow.
- Rechecked 65 routes, including all ten guide days and the electrical reference,
  at those four widths.
- Verified reload persistence of the selected answer, revision note, bookmark and
  electrical checklist. Personal markup remains literal text.
- Reloaded offline with all 512 questions available and no external resource
  requests. No browser console errors or warnings were observed.

Browser checks used an isolated Chrome context, leaving the user's saved study
progress untouched. Other browser engines were not directly tested in this update.
Checks support the content review; they are not a formal proof of every conceptual
statement or a prediction of examination questions.

## Using the update

Refresh the existing index.html at the same location. The storage key and question
IDs remain unchanged, so saved progress in that browser is retained. Export progress
before changing the file location or moving to another browser/device.

The two earlier PDFs are retained. These richer interactive lessons are additions
to the HTML edition.
