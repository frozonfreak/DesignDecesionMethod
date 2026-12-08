# Acceptance criteria and validation

Pick a few criteria matched to the design. Do not use a fixed score or a universal time or click limit.

## Record format

Task and audience and device / expected outcome / metric or check / target / method / result (or "not tested").

Label each target as evidence-based (from the brief, a standard, or data) or proposed. Never fabricate a measurement.

## Examples (adapt, do not copy)

- **Portfolio.** A representative visitor can identify the service, find a relevant project, and find a way to make contact. Check with a task study. For a mockup alone, record only whether those routes and content are present.
- **Repeated operational task.** Compare completion time and correction frequency against the existing workflow under comparable conditions. Any state that must stay meaningful when the view changes (for example a selected row under a filter) stays visible where the user acts, not only in a status message.
- **Form.** Valid entries survive a validation error, and the route to correct the error is clear. Test this manually. Measure completion separately if research is available.

## Whole-experience checks

For material composition changes, use the [shared composition guidance](adaptive-composition.md) to select checks for the affected journey. Give candidates the same tasks, verified facts and supported actions. Use comparable devices, input and conditions when testing. Examples include finding a material condition before committing, explaining a demonstrated workflow, completing recurring work with fewer corrections, or resuming after an interruption with prior work intact. Check that decision-critical information and actions remain usable across relevant layouts and fallback routes.

Reviewing a concept can establish that the design shows a route or condition. Observing representative users can reveal whether they find and understand it. Treat clicks, dwell time and scroll depth as behaviour or exposure signals. A claim about comprehension, trust or the cause of a change needs evidence that measures that outcome directly.

## Communication and landing-page checks

For landing pages and related entry experiences, use `modules/landing-pages/validation.md` relative to the skill root as the authority for page-specific acceptance and non-regression checks. Its outcome (pass/fail/not applicable/unverified) is separate from the validation method. Keep DDM's general evidence levels below; the module's “heuristically reviewed”, “automatically checked”, “manually tested” and “user-research validated” correspond to those same levels, not stronger evidence. A proposed result is unverified.

Use the module's optional review template or the existing project record, without requiring duplicate reports. Continue to label each DDM review finding keep, change or defer, independently of its ULPG outcome and method.

## Evidence levels

| Level | Can support | Cannot support |
|---|---|---|
| Proposed | A target to aim for | Any claim about the result |
| Heuristic review | Likely problems, effort comparisons | Task-completion rates |
| Automated check | Specific rule failures | Overall accessibility or usability |
| Manual test | Behaviour of a flow, keyboard and focus | Population-level outcomes |
| User research | Real task outcomes for the sampled users | Claims beyond the sample |

Say which level each statement rests on. Do not claim research, certification, or compliance without evidence for that claim.

## Balance

Balance speed against comprehension, error prevention, and satisfaction. Do not optimise clicks or conversion at the cost of informed choices. Re-evaluate when material changes or observed problems justify it.

## Reviews

Label every finding keep, change, or defer. Present speculative additions as optional exploration. Do not silently migrate existing design decisions when upstream guidance changes.
