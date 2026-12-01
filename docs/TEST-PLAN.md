# PageProof | Test plan

**Planned, not run.** Assign a reviewer who did not tune the MVP. Record fixture/dataset version and rights, build revision, device/browser if applicable, baseline results, observed result, and reproduction notes.

## Test cases and controls

20 labeled questions covering Tamil, English, mixed-language terms, and unanswerable requests. Include a citation-to-page check, tab order and visible focus, zoom, and screen-reader reading order.

## Acceptance criteria

Measure answer correctness, citation accuracy, unsupported-claim rate, task time, and completion. A broken citation or unsupported instructional answer is a release blocker for the demo cases.

## Release checks

- [ ] Negative case and unsupported inputs fail cleanly.
- [ ] Demo interaction works from a clean browser or local setup.
- [ ] Independent reviewer can reproduce at least one positive and one negative case.
- [ ] Baseline, limitations and failure examples are visible in the evidence.
