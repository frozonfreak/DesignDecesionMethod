# Interaction and storytelling decisions

Use the relevant table when an interaction could change what people understand, find, compare, inspect or do. Treat the rows as optional choices. For landing pages, apply the relevant sections of [the landing-page module](../modules/landing-pages/GUIDE.md). For implementation and conformance, apply the project's Web HIG or other applicable interface guidance. Use specialist guidance for spatial experiences and complex visualizations.

## Make the decision

1. Name the user goal and the information, relationship or state the interaction would reveal. When those relationships affect navigation, routes or screen structure, produce or reuse the verified object map before laying out the experience. Derive story order and inspection points from that map and the user's questions.
2. Compare credible options using the same facts and essential actions. Start with the simplest suitable layout or control. When added interaction could change the outcome, compare a limited treatment and a more immersive one. Record what improved or became harder to read, find, operate or recover from.
3. Use the existing decision record for consequential choices. Note the intended outcome, alternatives considered, rationale, fallback or recovery, and observable acceptance criteria. Use [the validation reference](acceptance-and-validation.md) to label the evidence.
4. Test the outcome suited to the task, such as explaining a change, finding a detail, making an informed comparison or completing an action. Where applicable, check keyboard and touch use, focus, zoom and reflow, reduced motion, slow or unavailable media, and performance on representative devices. Reserve claims about user outcomes for observed evidence.

When multiple techniques compete for attention across the same journey, apply the [combined-demand review](adaptive-composition.md#review-combined-demand) alongside the per-technique checks above.

## Scroll-driven storytelling and navigation

| Technique | When to consider it | What to verify |
| --- | --- | --- |
| Vertical scrollytelling | An ordered sequence explains a process or transformation. Compare it with readable vertical sections and labelled stills. | Readers can explain the sequence and reach a specific chapter or action directly. |
| Horizontal scrollytelling | Sideways progression expresses a meaningful spatial relationship or chronology. Compare it with a vertical sequence. | People reach every panel and leave the sequence with predictable scrolling. The linear layout keeps its meaning at narrow or zoomed viewports. |
| Sticky scene / pinned visual | Several explanations refer to the same object or diagram. Compare pinning with repeating or stacking relevant details inline. | Short viewports and zoom leave enough room to read, and the pinned visual keeps focused controls visible. |
| Step-triggered scene changes | A few discrete states carry the explanation. Compare scroll thresholds with explicit steps or static annotated states. | Fast scrolling and reversing direction show the state for the current step. Each key state remains reachable directly. |
| Continuous scroll scrubbing | Intermediate states explain a change that keyframes alone could miss. Compare with labelled stills or a user-controlled player. | People can inspect the relevant intermediate state. The fallback preserves the essential explanation. |
| Scrollspy / active chapter navigation | Readers jump between sections and benefit from seeing their current chapter. Compare with a simple linked contents list. | Direct links, keyboard navigation and backtracking preserve orientation and the expected active chapter. |
| Reading progress indicator | In a long, finite piece, readers benefit from estimating what remains. Compare with section counts or a contents list. | The indicator reflects the reading path when optional sections or media change page length. |
| Scrolljacking | Preserve native scroll as the default. Solve the underlying need for sequencing or grouping with a bounded panel, explicit steps or ordinary sections. | Page navigation, direction, exit and backtracking behave predictably across supported inputs. |

## Guided stories

| Technique | When to consider it | What to verify |
| --- | --- | --- |
| Interactive slideshow / click-through story | Authored scenes need a deliberate order and people should control the pace. Compare with an inline sequence. | People can revisit, skip to, or link to the scene they need, and can explain how the scenes relate. |
| Swipeable carousel | Related items can be browsed in any order and showing them side by side adds little. Compare with a grid or list. | People can discover additional items, operate visible controls with supported inputs, and reach essential information directly. |
| Interactive timeline | Dates, elapsed time or ordering answer a user question. Compare with a dated list. | Readers can find a milestone and interpret gaps, concurrent events or approximate dates correctly. |
| Story map / map-led narrative | Place, distance or routes carry the story. Compare with an annotated static map and a location list. | Readers can locate a chapter's place and understand the relationship without operating the map. |
| Branching narrative | Choices produce meaningfully different paths or outcomes. Compare with a single sequence or a set of direct links. | People can explain a choice's consequence, backtrack and recover context on another branch. |
| Guided tour / walkthrough | An unfamiliar workflow or capability is easier to understand by trying it. Compare with in-context help or a short illustrated guide. | People can skip or leave the tour and perform the task independently. Simulated and real actions are clear. |
| Interactive video | Choices, chapters or questions depend on a precise moment in footage. Compare with a chaptered video and separate controls or text. | People can reach and operate an interaction at their own pace, and essential content is available through an equivalent route. |
| Multimedia longform / digital feature | Different media explain complementary parts of a single editorial story. Compare with text and selected stills. | Readers can follow the argument, locate evidence and understand the essential story when a medium is unavailable. |
| Guided-to-free exploration (martini-glass narrative) | People need a common explanation before asking their own questions. Compare with direct entry to exploration. | First-time users can follow the explanation and experienced users can reach exploration directly with the context they need. |
| Drill-down story | Readers start with a common overview and pursue different relevant details. Compare with a flat story or linked detail pages. | People can find a detail and return to the overview with their place and context intact. |

## Visual motion and scene transitions

| Technique | When to consider it | What to verify |
| --- | --- | --- |
| Shared-element transition | The same object appears in two views and visual continuity could help people keep their bearings. Compare with an immediate transition and a persistent title or image. | People recognize the selected object and destination with motion enabled and in the reduced-motion experience. |
| Animated infographic / chart transition | Tracking how the same marks change answers a question about time, structure or grouping. Compare with side-by-side charts or labelled states. | Readers can identify the change and interpret the values correctly. The equivalent static view retains scales, units and relevant uncertainty. |
| Microinteractions | A small local response helps people tell whether an action worked or a state changed. Compare with immediate text or a persistent status. | People can distinguish pending, completed and failed actions through the project's accessible feedback. |

## User-controlled reveals and comparisons

| Technique | When to consider it | What to verify |
| --- | --- | --- |
| Progressive disclosure | Secondary detail would interrupt the main task if shown up front. Compare inline disclosure, such as an accordion, with a separate detail view. | People find optional detail on demand and see decision-critical information before the action it affects. |
| Tabbed views | Related views occupy the same space and can be read independently. Compare with stacked sections if people frequently compare the contents. | People know which view is active, can reach and switch views with supported inputs, and retain context where needed. |
| Hotspots / interactive annotations | The position of a detail on an object helps explain it. Compare with numbered callouts and a labelled list. | People can locate and understand each important detail through both the visual and its equivalent accessible route. |
| Before-and-after comparison slider | Two views of the same subject align and a shared frame makes differences clearer. Compare with side-by-side images. | People identify the relevant differences and can inspect both states without dragging. |
| Zoom / magnification | Fine visual detail informs an assessment. Compare with labelled close-ups at useful sizes. | People can locate the detail, read or inspect it, and return to the overall view without losing context. |
| Lightbox / focused media viewer | A larger viewport helps inspection and people can temporarily set aside the surrounding content. Compare with inline enlargement. | People can enter and exit with supported inputs and return to the item and focus position they came from. |
| Product configurator / live preview | Choices materially change appearance, fit or assembly. Compare with variant photos or a concise selector. | People can explain the selected configuration and distinguish what the preview shows from actual availability, price and fit. |
| Interactive calculator / what-if simulation | Changing assumptions helps people compare outcomes. Compare with worked examples or a fixed table. | People can identify the inputs, units and assumptions, and interpret the output as an estimate where applicable. |
| Brushing and linking | Selecting items in one view reveals meaningful relationships in another. Compare with a shared filter or a single view with details. | People can tell what is selected, which views changed, and how to clear or reproduce the selection. |
| Filter, drill-down, and details on demand | People need to narrow a broad set, investigate an item, and return to the set. Compare with search, categorization or direct browsing. | People find a relevant item, understand empty results and recover their filter and place after inspecting details. |

## Spatial and immersive techniques

| Technique | When to consider it | What to verify |
| --- | --- | --- |
| 360° product spin | Multiple angles help people judge an object's shape or finish. Compare with a labelled set of views. | People can reach the decision-relevant angle through supported controls or equivalent stills. |
| Interactive 3D model | Depth, proportions or relationships between parts are difficult to convey with stills. Compare with multiple views and annotations. | People can locate the feature, reset orientation and understand relevant dimensions or limitations. |
| Exploded view / cutaway | Hidden parts, layers or assembly order matter. Compare with a labelled cross-section or step diagrams. | People can identify parts and explain how they connect or fit together, including in a static explanation. |
| Virtual tour / panoramic scene | Being able to look around and move between viewpoints answers questions about a place. Compare with a plan and labelled photos. | People can find a location, stay oriented and return from a viewpoint with supported inputs. |
| Web AR / virtual placement | Judging scale or placement in the user's surroundings materially helps a decision. Compare with measured dimensions and photos. | On supported devices, people understand the limits of placement and scale and can use an equivalent route when AR is unavailable. |
| Web VR / immersive exhibit | Presence, scale or spatial movement serves the experience's purpose. Compare with a guided desktop or panoramic version. | On target devices and inputs, people can orient, navigate and exit. Evaluate comfort and access against the applicable platform guidance. |

## Finding an item in a collection

A tool-hire catalog serves both a contractor who knows the drill model and a homeowner choosing equipment for the first time. Start both tasks with the same inventory and a simple list. Choose how people find candidates separately from how they reveal more results.

| Decision | Options to compare | Proposed check |
| --- | --- | --- |
| Starting point | Search by name or identifier for the contractor. Try categories by job for the homeowner. Offer grouped suggestions only if names genuinely refer to different things. | Locate a named drill and explain why an unfamiliar tool suits the job. |
| Narrowing | A few categories may suffice. Try facets when size, power supply and availability vary independently. | Identify active criteria, undo the constraint that caused zero results, inspect an item and recover the previous list position and filters. |
| Location | Compare a list with pickup addresses against a synchronized map and list when geography changes the choice. | Choose a depot along a planned trip. Repeat using addresses and route information in the list alone. |
| Loading | Compare numbered pages for bounded work and repeat visits, Load more for incremental browsing, and continuous loading for sustained discovery where people can recover their place. | Leave midway, return to the same item and continue without repeating the search. |

## Organizing operational work

A supervisor corrects yesterday's quantity on a phone most mornings. Compare one inline edit with opening a short form. Extra steps earn their place if the supervisor needs related facts to avoid correcting the wrong record. For a first-time supplier submission, compare a single form with a sequence when the first answer determines which evidence is needed. Consider a resumable task list when independent sections can be completed across sessions. Add review before commitment when correction afterward requires another person's intervention.

If the supervisor's day starts with unresolved exceptions, compare a queue with the ordinary record list. For repeated inspections compare master–detail with separate pages on the target device. Record frequency, familiarity, error cost and recovery effort in the existing decision record.

**Proposed check.** Have each role identify the current state, next actor and available action. Interrupt a submission, resume it, edit from review and retry after one part fails. Compare repeated entry and navigation with the simpler flow and check that decision-critical facts remain visible. Use the adopted components and project standards to verify keyboard, touch and assistive-technology operation.
