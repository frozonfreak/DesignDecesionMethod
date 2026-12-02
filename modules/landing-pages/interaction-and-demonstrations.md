# Interaction and demonstrations

Read [module scope and section routing](GUIDE.md) first. Numbered sections below retain ULPG v0.4.0 wording.

## Retained DDM representation refinements

These DDM heuristics supplement section 6 without changing ULPG's requirement levels. Match diagrams to actual relationships and distinguish proposed from supported behavior. For charts, retain source data, units, periods and appropriate uncertainty. For comparisons, use comparable attributes and expose material exclusions and unknowns. Verify photography usage rights; stock imagery cannot establish product capability. Keep screenshots legible enough to explain the relevant workflow. Choose video when change over time needs explanation, with applicable captions, alternatives and loading fallbacks. Use prose when media adds no useful information.

On mobile, a large demonstration can follow the first viewport if essential context and relevant actions remain easy to reach. This is a contextual choice, not a fold height or text/image ratio rule.

### Scrollytelling and scroll effects

Use scrollytelling when a purposeful sequence helps visitors understand a process, transformation, or story. Start with readable vertical sections, labelled stills, or explicit steps. Compare an enhanced version with the simplest suitable option using the same facts and actions. Keep direct routes to key information and actions as described in section 4.3. Apply sections 6.1, 10, and 11 to the demonstration, accessibility, and enhancement. Where adopted, use Web HIG for implementation and conformance.

| Technique | When it earns its place |
| --- | --- |
| Scrollytelling | Each section adds information in an order that helps readers understand the subject. The story can work with static visuals. |
| Scroll-driven animation | Scroll position controls animation progress and the intermediate states convey useful information. Use labelled steps when a few discrete states explain the same change. |
| Parallax scrolling | Layers moving at different speeds serve a specific spatial or editorial purpose. Remove nonessential parallax in the reduced-motion experience. |
| Scroll-triggered animation | A scroll threshold starts a time-based effect that helps orient or direct attention. Keep content and controls available before the effect runs. |
| Scroll scrubbing | Moving forward and backward through a scroll-driven animation helps visitors inspect a change. Make key states directly available through labelled steps or stills. |
| Sticky scroll animation | Keeping a shared visual in view helps connect it to successive explanations. Use a stacked layout where pinning crowds reading space or obscures focus. |
| Horizontal scroll storytelling | Sideways progression communicates a meaningful spatial relationship or timeline. Preserve normal page scrolling and provide a readable linear layout at narrow or zoomed viewports. |
| Scroll-driven image sequences | Motion explains a physical change a few stills or a user-controlled video would explain less well. Preserve meaningful key frames in the fallback and measure transfer, decoding, and rendering costs. |
| Scroll morphing | A change in shape, size, or position helps visitors follow the same object across states. Identify the start and end states and check rendering cost on a representative device. |

Record the visitor goal, why sequence or motion helps, the simpler option considered, the reduced-motion and unavailable-media experience, and the acceptance criteria in the existing decision record. A routine decorative effect only needs a decision record if it changes hierarchy, access to content, or how people act.

Check whether visitors can explain the intended point, find a specific detail, and reach the relevant action. Scroll depth describes exposure and leaves comprehension unverified. Check keyboard and touch use, focus visibility, reflow at zoom, reduced motion, and slow or failed media as applicable. For media-heavy or continuously animated sections, check scroll smoothness on a representative device and use section 12 for performance evidence.

Research supports treating guided reading and independent lookup as distinct visitor goals. Studies of privacy policies and medical data stories inform that choice, with outcomes specific to those interfaces. Test the selected treatment in the project context. Use the W3C draft for the distinction between scroll-driven and scroll-triggered timing. [Narrative Visualization](https://vis.stanford.edu/papers/narrative.html) · [Privacy policy study](https://arxiv.org/abs/2603.04367) · [Medical visualization study](https://doi.org/10.1016/j.cag.2023.06.011) · [W3C Scroll-driven Animations](https://www.w3.org/TR/scroll-animations/)

## 6. Visual representation

Select representations by their communicative purpose:

| Purpose | Suitable representation |
|---|---|
| Establish context or emotion | Authentic photography |
| Demonstrate software | Real product screenshots |
| Explain a sequence | Diagram or interactive walkthrough |
| Compare alternatives | Table or structured comparison |
| Show a trend | Chart with readable data |
| Show physical products | Accurate product photography |
| Demonstrate interaction | Accessible video or interactive example |
| Explain a concept | Illustration if it adds understanding |
| Present exact facts | Text, lists or tables |

- **MUST:** Make essential meaning available as accessible text or equivalent content.
- **MUST NOT:** Fabricate product screenshots, testimonials, results or customer evidence.
- **SHOULD:** Prefer meaningful imagery over decorative stock images.
- **SHOULD:** Optimize image loading and reserve layout space.
- **MAY:** Include interactive demonstrations when they materially aid understanding.

A text-heavy page is not inherently inferior to a visual-heavy one.

### 6.1 Interactive demonstrations

- **SHOULD:** Choose an interactive demonstration only when participation explains a capability better than a screenshot, diagram, video or text; consider effort, accessibility and loading cost.
- **MUST:** Represent capabilities and limitations accurately and identify illustrative/sample data, simulated behavior and live functionality where visitors could confuse them. Illustrative mockups must be clearly labeled and must not be presented as real product screenshots or evidence that unavailable functionality exists.
- **MUST NOT:** Imply that a simulated action sent a message, changed an account, completed a purchase or executed another real action.
- **SHOULD:** Provide a meaningful static explanation or equivalent fallback that preserves essential understanding when the demonstration is unavailable. Label a fallback so it is not mistaken for an operable control.

See section 11 for interaction and enhancement behavior.

## 10. Responsive, accessible and localized experiences

### 10.1 Accessibility and responsiveness

Landing pages **MUST** meet applicable project accessibility obligations and **SHOULD** target [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/) as the baseline where no stricter requirement applies. Teams adopting Web HIG must follow its applicable normative requirements.

Core expectations include semantic headings, logical reading order, keyboard accessibility, visible focus, sufficient contrast, useful image alternatives, usable targets, responsive reflow, resizing, accessible media and reduced-motion support.

- **MUST:** Preserve essential meaning, content and actions across supported viewports.
- **MUST:** Not depend exclusively on hover or motion for essential actions.
- **SHOULD:** Test representative mobile, tablet and desktop contexts.

### 10.2 Layout elasticity and localized content

Text expansion differs by language, phrase, script, context and interface element. A single horizontal expansion percentage cannot guarantee localization quality.

- **MUST:** Preserve critical text, meaning and functionality without unintended clipping, overlap or inaccessible controls in the locales the product supports.
- **SHOULD:** Prefer content-driven sizing, flexible wrapping and resilient layout over brittle fixed-height text containers; a fixed size is permissible only if content remains accessible and its constraints are justified.
- **SHOULD:** Test translated navigation, CTA labels, cards, prices and form content across representative viewport and zoom settings.
- **SHOULD:** Verify directionality, logical properties and bidirectional behavior when right-to-left or mixed-direction languages are supported.
- **SHOULD:** Test font support, line height and character shaping for non-Latin scripts, including relevant languages such as Tamil.
- **MAY:** Use 40% text expansion as **one stress-test heuristic**, not a universal MUST threshold or proof of multilingual readiness. Define any project-specific expansion tests and failure criteria explicitly.

## 11. Motion and interaction

Motion may communicate feedback, continuity, spatial relationships or narrative.

- **MUST:** Preserve essential content and actions without animation.
- **MUST:** Respect applicable reduced-motion requirements.
- **SHOULD:** Prefer motion with an identifiable purpose.
- **MUST NOT:** Make scroll-controlled animation the only route to essential information.
- **SHOULD:** Avoid unnecessary animation on routine controls.
- **MAY:** Use expressive sequences or interactive storytelling when suitable.

### 11.1 Progressive enhancement and demonstration states

- **SHOULD:** Build from meaningful content and supported essential routes, then add optional demonstrations or storytelling. If an essential task needs scripting or a service, explain dependencies and provide a useful recovery route when unavailable.
- **MUST:** Keep demonstrations operable with applicable keyboard and assistive-technology support; do not rely solely on dragging, hover or motion for essential meaning or actions.
- **SHOULD:** Address loading, unavailable, error, completion and reset states as relevant, including slow or failed enhancement. Preserve the static explanation or equivalent fallback described in section 6.1.
- **MUST:** Distinguish simulated completion from real execution in feedback as well as initial labels.
