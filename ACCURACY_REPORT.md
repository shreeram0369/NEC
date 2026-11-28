# NEC Computer Engineering: HTML edition review

Reviewed 24 September 2026.

## Coverage

- 512 distinct question IDs, matching the previously authored bank.
- 192 priority questions, matching the prior guide's selection.
- 60 syllabus subtopics, each with an 8- or 12-question full set.
- Four distinct answer options and one marked answer per question.
- An explanation and an individually written revision tip for every question.
- All 1,536 wrong options have a selected-option explanation, alongside a
  question walkthrough, memory aid, exam cue and the existing revision tip.
- Two disjoint 80-question mixed drills reuse nonpriority bank questions.
- All 192 priority items appear exactly once in the main Day 1–8 allocation.
  Day 9 uses mixed practice; Day 10 uses recall and personal error repair.

## Review method

All stems, options, answers and explanations were read and reviewed in the HTML
conversion. Numerical and algorithmic checks were supplemented by source-based
concept review. C examples use C11 and C++ examples use C++17-compatible rules.
The embedded reference list includes language specifications, university teaching
materials, textbook authors' resources, protocol specifications, official technical
documentation and selected official NEC legal materials.

The existing content-check script passed its 129 targeted calculation, logic, SQL,
algorithm and programming item checks. Supplementary checks cover counter widths,
CRC/Hamming distinctions where applicable, universal-gate construction, queue
indexing, tree formulas, recurrence scaling, logic resolution and further arithmetic.
The combined scripts include checks associated with 155 distinct questions. Some
checks are structural or exact-answer guards; this count is not a claim of 155
independent mathematical proofs.

Representative well-defined C11 and C++17 examples were compiled. The clarified
Box constructor and virtual-dispatch declarations were compiled again. The Box
case additionally checks that direct construction is permitted, implicit int-to-Box
conversion is not, and the supplied string/nullptr alternatives do not construct Box.
Undefined C behavior is judged by the language rule, not by executing it and
claiming that one observed output is portable.

## Clarifications from the previous PDFs

| ID | HTML clarification | Reason |
| --- | --- | --- |
| Q108 | Names `&p->value` explicitly and explains the other member-access expressions. | “The last option” became inaccurate after answer shuffling. |
| Q115 | Specifies a non-static C++ member function. | Static member functions have no implicit `this`. |
| Q126 | Supplies `struct Box { explicit Box(int) {} };`. | Makes public access and the available user-declared constructor explicit. |
| Q129 | Supplies full public `struct B` and `struct D : B` declarations. | Removes access/inheritance assumptions from virtual dispatch. |
| Q292 | Defines `front` as next removal, `rear` as next insertion, and equal indices as empty. | Circular-queue formulas depend on the index convention. |
| Q294 | Specifies no sentinel node. | A sentinel-based circular list can have a different previous-link target. |
| Q313 | Replaces “non-key” with “belongs to no candidate key.” | Uses the precise meaning of a non-prime attribute. |

No key changes or exclusions were required after these clarifications. Original
question IDs and priority flags were retained. The older PDFs were not overwritten;
use this HTML edition's wording for these items.

## Browser and grading checks

- All 2,048 options were submitted through the actual quiz interface: four choices
  for each of the 512 questions, using fresh attempts.
- Every submission produced the expected correct/incorrect result, marked the
  correct option, displayed the explanation and revision tip, and locked the answer.
- Submitting again did not increase the attempt count or score.
- All 24 answer orders for every question were checked, yielding 49,152
  choice-level grading checks with no mismatch.
- A mixed correct/incorrect topic attempt produced the expected 4/8 score.
- Restart confirmation/cancellation, fresh scoring and retained history passed.
- Saved questions, notes, duplicate checklist controls and reload persistence passed.
- JSON progress export/import and malformed answer/order rejection passed.
- Question-ID search and safe display of literal markup in a personal note passed.
- Set and guide launch files reached the shared application and retained progress.
- Nineteen representative routes, including all ten days, were checked at 320, 390,
  768 and 1440 CSS pixels wide without document-level horizontal overflow.
- The app reloaded with network access disabled, with all 512 questions available
  and no external script, stylesheet or resource request.
- No browser console errors or warnings were observed in the final checks.

Checks were run in Chrome. The implementation uses standard browser APIs and a
responsive layout; this is not a claim that every browser/device has been tested.

## Evidence limits

The supplied official syllabus controls topic organization. The supplied model has
100 questions but no official answer key in the provided file. Three public sets
contain 240 numbered reconstructed prompts, overlap with other collections, and
include questionable keys or missing context. They inform concept patterns and do
not establish authenticated appearance frequencies. An official prior-exam archive
was not found among the reviewed resources.

The app distinguishes syllabus coverage, observed analogues and analytical study
priority. Its chapter counts are practice allocation, not official exam weights.
Mixed drills are learning exercises, not confirmed replicas of sitting-specific
marks, duration or rules. Refer to current official NEC instructions for your exam.

Automated checks supplement direct reasoning and references. They cannot establish
that every conceptual interpretation is formally proven. Known source ambiguities
are documented in the app instead of being reproduced as certain answers.

## Math and electrical reference update

The HTML now includes locally rendered KaTeX mathematics and a separate 43-entry
beginner electrical reference. All quiz options were submitted again after the
formatting update. See [the update review](MATH_AND_ELECTRICAL_REVIEW.md) for the
full scope, calculations, grading, mobile and offline checks.

## Detailed learning-feedback update

All 512 questions now include expanded lessons and explanations for every wrong
option. The original grading fields are unchanged. See [the learning-feedback
review](LEARNING_FEEDBACK_REVIEW.md) for content coverage and the latest browser,
worked-step, math, persistence and offline checks.
