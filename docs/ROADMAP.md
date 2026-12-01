# PageProof roadmap

**Current state: planned, not implemented.** Role names below are suggestions, not assignments. Deliverable status is tracked in [DELIVERABLES.md](DELIVERABLES.md).

## Goal and scope
A learner who gets a plausible answer still needs to find the original paragraph and check whether a technical term was translated correctly.

**MVP:** One owner-authorized course unit, page-linked excerpts, a small teacher-checked Tamil–English glossary, keyboard-first controls, and a clear abstain when sources lack the answer. Link an answer to the exact page and excerpt.

## Milestones and exit gates

### M0 · Course consent and evaluation setup [current]
**Proposed owner:** project lead. Choose one authorized course unit and a fluent subject reviewer. If targeting Rack It Up keep code and executable artifacts out until the official start.

**Exit:** written scope decision, constraints confirmed, and a named owner for implementation and QA.

### M1 · First end-to-end slice
**Proposed owner:** builder. Answer one bilingual lookup with a passage and page link; demonstrate an unanswerable question and keyboard-only navigation.

**Exit:** a teammate can reproduce the first slice, including one failure case, from documented steps.

### M2 · Baseline and held-out evaluation
**Proposed owner:** QA/data reviewer. Evaluate 20 labeled questions and five student task sessions if consented; compare against the source PDF using accuracy, time, and citation resolution.

**Exit gate:** Measure answer correctness, citation accuracy, unsupported-claim rate, task time, and completion. A broken citation or unsupported instructional answer is a release blocker for the demo cases.

### M3 · Demo package and release review
**Proposed owner:** release/demo lead. Ship a small reproducible course demo, verify keyboard and screen-reader states, and avoid broad accessibility or learning-outcome claims.

**Exit:** exact revision, observed QA, limitations, and deliverables agree. An organizer receipt is a separate item, not implied by release readiness.

## Decisions to record
- **In scope:** one end-to-end use case in the [MVP](MVP.md).
- **Hard boundary:** No student-identifying uploads or unsourced answers.
- **Open:** who owns each milestone, data access, and the smallest stack that can meet M1.
- **Pause if:** M0 cannot clear, the baseline is not reproducible, or the dominant risk in [JURY-REVIEW.md](JURY-REVIEW.md) cannot be tested.

## Event reference
[Rack It Up Student Life & Learning](https://rackitup.karmaenterprises.tech/); no build before the official start if entered.
