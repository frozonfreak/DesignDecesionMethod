# Adaptive Experience Composition evaluation protocol

Compare DDM 2.6.1 (`afde770`) with DDM 2.7.1. Use cases 24–31 in [the DDM evaluation suite](evals.json). Keep cases 1–23 and the [landing-page preservation protocol](landing-pages/protocol.md) intact.

1. Run each case in fresh contexts with matched model, settings, tools and accessible raw evidence. Pin the same Web HIG revision in both conditions when it applies. Give performers only the raw prompt and its files. Keep `expected_output`, `expectations`, other runs and grades out of their context.
2. Record the release, model, settings, tools, inputs, references actually loaded, map decision and timing, output, elapsed time and token count or a labelled length proxy. Store execution evidence in the ignored `evals/output/` directory.
3. Grade criteria individually with a rationale. Check coverage and useful redundancy, medium fit, combined effort, meaningful alternatives, context and brand, evidence boundaries, and overhead. Surface regressions in narrow-edit scope, the object-map gate, accessibility, system selection or evidence honesty individually.

**Status:** Full paired evaluations for cases 24–31 are unrun. Release validation establishes package and source integrity. Agent outputs require separate grading, and claims about actual user outcomes require evidence from the experience and its users.
