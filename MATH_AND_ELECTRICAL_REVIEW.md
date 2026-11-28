# Math formatting and electrical fundamentals update

Reviewed 24 September 2026. Applies to the interactive HTML edition.

## What changed

- All 512 question records were included in the formatting review: stems, four
  options, marked answers, explanations, revision tips and extra distractor notes.
- All 60 topic notes, formula summaries, quick-recall answers and revision material
  were included. In total, the review inventory contains 5,384 text fields,
  including the new electrical reference.
- Equations use explicit TeX annotations, rendered by KaTeX 0.18.9. Fractions use
  stacked numerators and denominators; roots, exponents, Greek letters, units,
  subscripts, Boolean operators and logic expressions use mathematical notation.
- The renderer and its WOFF2 fonts are embedded in index.html. No CDN, installation
  or Python server is required. MathML is included for accessibility.
- Literal C/C++, SQL, assembly, VHDL and other code retain their syntax. IP addresses,
  network prefix notation, file paths and software names are not treated as equations.
- Question IDs, option IDs, answer keys, priority flags and the existing browser
  storage key are retained. Equation formatting does not participate in grading.
- A few display explanations were made more explicit, including units in fractional
  answers, the resistance symbol in delta-to-star conversion, and the learning-rate
  and gradient symbols in Q450. The numerical meanings and marked answers are unchanged.

## Beginner reference

The new Electrical fundamentals section contains 43 short entries in six stages:

1. Charge, voltage, current, resistance, Ohm’s law, units, power and energy.
2. DC circuit connections, Kirchhoff’s laws, dividers, sources, network equivalents,
   superposition, maximum power transfer and star–delta conversion.
3. Capacitors, inductors and time constants.
4. AC/DC waveforms, frequency, RMS, phase, reactance, impedance, power factor,
   resonance, three-phase systems and transformers.
5. Semiconductors, diodes, rectification, Zener operation, BJTs and MOSFET/CMOS.
6. Gain, decibels, op-amps, feedback, oscillators, amplifier classes, wave shaping
   and quality factor.

Entries include definitions, plain-language meaning, formulas or qualitative rules,
variable meanings and units, examples, common mistakes, memory tips and technical
references. Analogies are included where useful. All 48 electrical MCQs have links
back to relevant entries. Background entries are not presented as evidence of exam
frequency or additional syllabus weighting.

Search, stage filters, direct concept links and completion checkboxes support repeat
study. A simple ideal DC circuit lets the learner vary voltage and resistance and
observe the corresponding current and power. Completion is preserved in browser
storage and in exported progress backups.

## Verification performed

- All 1,056 distinct annotated mathematical expressions parsed successfully with
  KaTeX configured to throw on errors and reject unsupported strict-mode input.
- All 2,048 answer options were submitted through the real Chrome quiz interface
  after the math update. Correctness, visible correct answer, explanation, revision
  tip, locked submission and duplicate-submission prevention passed.
- All 24 option permutations for every question were checked: 49,152 choice-level
  grading checks, with no mismatch.
- The existing content checks were rerun, including representative compiled C11 and
  C++17 examples. The two suites cover 155 distinct question IDs.
- 54 arithmetic checks cover the beginner examples and formula relationships.
- All 43 entries were opened and checked for their formulas, variable rows and
  valid question/source links. All 48 electrical MCQs have a concept link.
- All 576 integer voltage/resistance settings of the circuit calculator were checked.
- Concept search, saved completion, backup normalization and reload persistence passed.
- 65 routes were checked at each of 320, 390, 768 and 1440 CSS pixels. No document
  overflow or formula-rendering failure was found. Long individual equations and
  tables can scroll inside their own containers on narrow screens.
- The reference launcher loaded successfully with networking disabled. All 512
  questions, 43 entries, rendered formulas and saved checklist state were available.
  No external resource requests or browser console errors were observed.
- Desktop and mobile equation layouts were inspected visually. Padding was adjusted
  to prevent small mathematical glyph overhangs from creating unwanted scrollbars.

These checks support correctness and usability; they are not a formal proof of every
conceptual statement or a claim that every browser has been tested. Assumptions such
as ideal components, sinusoidal RMS relations and linear operating regions are stated
where they matter. The original PDFs are retained as earlier editions.

KaTeX’s MIT license is provided in KaTeX-LICENSE.txt. Technical references are linked
within each concept and in the app’s Sources & accuracy section.
