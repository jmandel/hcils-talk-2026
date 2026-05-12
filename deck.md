# Without Special Effort — Deck

A design + content brief for an experienced illustrator/designer who will hand-craft every slide. The visual touchstone is the **SMART Evolution** timeline graphic (`smart_evolution_inspiration.png` in this folder). The deck should feel like a natural extension of that visual family — Josh's work on SMART on FHIR is part of the talk's argument, so the design language should be of-a-piece with it. Designer is welcome to deviate where a slide calls for something different; the descriptions below are the intent, not a constraint.

The talk runs ~30 minutes + Q&A for clinical informatics fellows, faculty, and health IT staff. Audience knows what FHIR, US Core, and prior auth are.

---

## 1. Design system

### 1.1 Palette

Drawn from the SMART starburst. Suggested hex values (designer may refine to match SMART's exact tokens):

- **Cobalt** `#205CB1` — primary; "core data" anchor; rule lines, axis colors, the agent figure.
- **Amber** `#B35E00` — "complete data still hard"; warm warning color for friction slides.
- **Teal** `#007E73` — "delegated work"; agents and futures.
- **Magenta** `#C53A8A` — sparingly: dates, hot quotes, the *now* marker on timelines.
- **Sun** `#F4B400` — accent on icons and year labels.
- **Lime** `#6FB52E` — accent; status-good indicators.
- **Ink** `#191B1F` — body text and primary line work.
- **Mist** `#5C6069` — secondary text, faint rules, captions.
- **Page** `#FFFFFF` — primary background.
- **Page-tint** `#F7F8FB` — secondary panels and quote blocks.

The three propositions of the talk bind to colors throughout: **blue = core data**, **amber = complete data**, **teal = delegated work**. When an agent is the subject of an action, it carries a faint starburst halo in mixed-palette hues.

### 1.2 Typography

- **Display:** geometric humanist sans (Inter Display or Aptos Display feel). Tight tracking. Used for titles and large numbers.
- **Body:** same family, Regular. Used for subtitles, captions, list items.
- **Mono:** small role for URLs, FHIR resource names, TSV columns, code-shaped facts.
- **Hierarchy:**
  - Title 40–54pt, Ink, weight 700
  - Subtitle 22–28pt, Mist, weight 400
  - Body 18–22pt, Ink
  - Caption 14–16pt, Mist
- **No italics for emphasis** — use color or weight. Quotes are pulled out into typographic blocks rather than italicized inline.

### 1.3 Iconography

- **Line-based, two-tone.** Single Ink stroke + one palette accent. No gradients, no drop shadows, no glassmorphism, no isometric-tech cliché.
- **Stylization:** slightly hand-drawn, gently imperfect — rounded corners, asymmetric strokes, a little wobble. The reference for warmth is Christoph Niemann or early Pomme Chan rather than vector-stock icon packs.
- **Recurring subjects, drawn fresh as needed:**
  - **Agent figure** — a small humanoid stand-in: a stylized version of the SMART starburst with two tiny dots for eyes. Always carries a small clipboard or magnifier when "doing." Reappears across the deck as our protagonist.
  - **Fax machine** — squat, friendly, lightly absurd. Used wherever the current workflow is shamed.
  - **Paper form** — folded ROI/RoI form with a tiny "(b)(10)" stamp.
  - **Pill bottle / prescription pad** — for the prior-auth arc.
  - **TMS coil** — figure-eight magnetic coil hovering near a stylized head silhouette, used in slides 20–21.
  - **Receipt slip** — small ticket with dashed left edge and three printed lines (`asked` / `shared` / `why`); reappears whenever provenance is invoked.

### 1.4 Recurring graphic motifs

1. **Timeline rail** — horizontal Cobalt line with circular year markers in palette colors. Mirrors the SMART Evolution graphic. Major recurring element.
2. **Five-point yardstick** — five small pictograms (📞-style person with phone, paper contract, fax machine, human queue, question mark) arranged as a horizontal scale. Introduced on Slide 3, reprised on Slide 13, and explicitly drawn down to two-points on Slide 25.
3. **Triad-color accents** — Cobalt / Amber / Teal columns and pills that match the three propositions. Color memory across the deck is intentional.
4. **The agent figure** — appears in Health Skillz (S8), Request My EHI (S12), the COIN exchanges (S21), and as the closing protagonist (S25).
5. **Receipt slip** — appears subtly anywhere we mention audit or provenance, and finally lands prominently on Slide 22.

### 1.5 Layout grid

- 16:9 canvas, 13.33" × 7.5".
- 0.6" outer margin.
- Optional 0.02" Mist rule beneath slide title, full inner-width.
- Bottom-right: page number, Mist 12pt mono.
- Bottom-left, all slides except S1 and S26: a tiny tagline in Mist 11pt that reads `without special effort` — the unifying thread.

### 1.6 Movement & transitions

The deck is read in person; assume static print would still convey the argument. Where a slide implies an order (e.g., a 4-step path), it is laid out left-to-right with clear arrows, not animated. The designer may choose subtle build-up animations for live presentation (chips appearing one-by-one), but every slide must read as a complete composition without animation.

---

## 2. Slide-by-slide

### Slide 1 — Title

**Composition.** Hero illustration occupies the top 55% of the canvas: an extended SMART-style timeline rail running edge to edge, picking up where the inspiration image leaves off and reaching just past 2026 before fading into white at the right edge. On the rail, three slightly larger dots — Cobalt at "2016," Amber at "now" (a magenta `2026` label hovers above), Teal at a faint dot ahead of "now." Tiny line-icons float above the rail at intervals: a smartphone showing a portal, a clipboard, a fax machine, a starburst-agent. The illustration style is light, friendly, almost editorial.

Bottom 45%, set against Page-tint with no border:
- Title in Display 56pt, Ink: `Without Special Effort`
- Subtitle in 28pt, Mist: `health data access, APIs, and agents`
- Tagline 22pt with `then` in Cobalt, `now` in Amber, `next` in Teal, separated by Mist slashes
- Speaker block bottom-left, 16pt Mist: `Josh C. Mandel, MD` / `Harvard Clinical Informatics Lecture Series` / `May 12, 2026`

No page number on the title slide.

### Slide 2 — Ten years in

**Composition.** Three equally weighted vertical cards across the canvas, each card the full height of the working area minus title space. Each card is `Page-tint` with a 4pt color rule along its left edge in the matched palette color.

- Card 1 — Cobalt rule. Headline: `core data shipped`. Below the headline, an illustration of a smartphone showing a friendly portal screen with a "Fetched ✓" check, surrounded by a halo of US Core resource icons (a pill, a beaker, a pulse line, a clipboard). One-line caption in Mist: `SMART / FHIR / US Core deployed at every major EHR`.
- Card 2 — Amber rule. Headline: `complete data still hard`. Illustration: a stack of 217 stylized folder spines (drawn loose, not literal), most with a hand-stamped letter grade visible — `D`, `D`, `C`, `D`, `F`, with one bright `A`. Caption: `217 product families graded — median grade D; 25% relabel C-CDA as "all EHI"; 53% with billing don't document it`.
- Card 3 — Teal rule. Headline: `agents arriving`. Illustration: the agent figure (starburst character) holding a clipboard, reading from a chart while a payer-side agent (different starburst variant) listens; a small receipt slip drifts down between them. Caption: `Health Skillz, Request My EHI, Banterop / HL7 Connectathon — already running`.

Title above the three cards: 36pt, Ink: `Ten years in.`
Underline rule in Mist runs full inner-width.

### Slide 3 — A working test

**Composition.** Single declarative slide. Top third: title `A working test.` in 44pt Ink, with a Mist subtitle directly underneath in 22pt: `Can a patient-authorized app or agent do the work without —`.

Lower two thirds: the **five-point yardstick** drawn as a horizontal banner. Five circular icon medallions, each ~1.4" diameter, in a row, connected by a faint Mist baseline (the "yardstick"). Each medallion has its illustration centered, with a tight one- or two-word label below in Display 18pt:
1. **vendor contact** — line drawing of a phone with a name tag dangling off it
2. **custom contract** — a sheaf of stapled paper with a fountain pen
3. **fax** — a friendly, slightly absurd fax machine with a curl of paper
4. **human queue** — a row of three identical stick-figures behind a velvet rope
5. **guesswork** — a question mark inside a thought bubble over a faceless silhouette

Each medallion's icon is in a different palette color (Cobalt, Amber, Magenta, Teal, Sun) — establishing the multi-color motif. Below the yardstick, a single Mist sentence centered: `If yes, the system works at agent-scale. If no — special effort.`

This yardstick will return on Slides 13 and 25. The five medallions should be drawn carefully here so they can be recognized later at smaller scale.

### Slide 4 — 2016: getting data was the project

**Composition.** Half-page illustration on the left (about 5" wide × 5.5" tall): a stylized scene of a 2016-era hackathon-meets-conference room. A whiteboard with `SMART on FHIR` half-erased, sticky notes drifting, a CRT-thick laptop, a coffee cup, a sketch of an EHR screen with a tiny "API?" speech bubble. Background uses Page-tint; lines in Ink with Cobalt/Amber accents. The mood is slightly nostalgic — pencil-line warmth, not corporate.

Right half: a four-bullet list, large 22pt Ink type, separated by light Mist rules:
- Pilots: Boston Children's, Duke, Argonaut launching
- ONC certification rules in flight; no FHIR mandate yet
- Patients had portals — apps had no reliable way in
- The basic question was: *can an app get clinical data at all?*

Title, top, 36pt: `2016: getting data was the project.`

### Slide 5 — How we got here

**Composition.** This slide IS a timeline — it directly echoes the SMART Evolution graphic. The full canvas (minus title space) is given to a horizontal Cobalt rail with five major year markers as colored discs:

- **2016** (Cobalt) `pilots and certification`
- **2018** (Amber) `SMART App Launch widely deployed`
- **2020** (Sun) `US Core stabilizes; Cures Act final rule`
- **2022** (Teal) `(g)(10) FHIR API mandated; info blocking enforcement`
- **2024–26** (Magenta) `Bulk Data; agents arrive`

Below each disc, a tight one-line caption (16pt Mist).

Above the rail, four tiny line-icon vignettes float at staggered heights — a SMART starburst near 2016, a stylized OAuth padlock near 2018, a stack of US Core resource cards near 2020, an information-blocking gavel near 2022, an agent starburst near 2026. Each vignette tied by a thin dotted line down to the rail.

Title above, left-aligned, 36pt Ink: `How we got here.`
Pull-quote bottom-right in Mist 16pt italic-not-italic: `Standards alone didn't ship this. Standards + regulation + implementation feedback did.`

### Slide 6 — Why each ingredient mattered

**Composition.** A 2×2 grid of equal-sized cards.

Each card has a colored ring icon top-left (similar to SMART Evolution's circular event markers), a one-line headline in 22pt Ink, and a single-sentence body in 16pt Mist.

- Top-left: Cobalt ring with a stylized OAuth padlock. `OAuth-based launch.` Body: `apps got a reusable authorization shape; one sign-in at the portal`.
- Top-right: Amber ring with a stylized resource card stack. `FHIR REST + resources.` Body: `a shippable API form with shared resource shapes`.
- Bottom-left: Teal ring with a stylized "minimum" floor plan icon (a small architectural floor symbol). `US Core.` Body: `a shared U.S. minimum that turned multi-site apps into product capabilities`.
- Bottom-right: Magenta ring with a stylized scale-of-justice that morphs into a server rack. `Certification + information blocking.` Body: `turned the standards into deployed infrastructure`.

Title top-left, 36pt: `Why each ingredient mattered.`

### Slide 7 — Core data: shipped and underused

**Composition.** Two columns separated by a faint Mist vertical rule down the middle.

Left column header in 24pt Cobalt: `available today, through US Core`. Below it, a 4×3 grid of small icon-medallions (1" each), each labeled:
`meds`, `labs`, `problems`, `allergies`, `vitals`, `encounters`, `immunizations`, `procedures`, `documents`, `notes (where supported)`. The medallions are full-color — Cobalt accents.

Right column header in 24pt Amber: `typically used by apps`. Below it, only **two** of the same medallions are reproduced: `meds` and `labs`. The other ten are present but rendered in Mist outline only — visible but unfilled — implying "available but not picked up."

Below the columns, centered, in 20pt Ink: `the floor is real — and underused. Query more of it.`

Title top, 36pt: `Core data: shipped and underused.`

### Slide 8 — Browser break: Health Skillz

**Composition.** A mock browser window dominates the canvas, drawn carefully (Ink chrome, a friendly rounded address bar, three colored dots top-left, a tab labeled "Health Skillz"). Inside the window's content area, a screenshot-style mockup of the actual Health Skillz UI: connect button, a list of recently fetched FHIR resource counts (e.g., `Conditions: 14`, `Observations: 322`, `DocumentReferences: 47`), an "Encrypted ✓" lock icon, and a "Send to Claude" button.

The address bar contains the URL in mono, large enough to read from the back row: `health-skillz.joshuamandel.com`.

Outside the browser frame, in the slide's bottom 1.5", three small Mist captions arranged horizontally:
- `connect via SMART on FHIR` (with the OAuth padlock icon from S6)
- `fetch full US Core + clinical notes` (with the document/clipboard icon)
- `analyze locally — server never sees plaintext` (with a tiny shield icon)

Top-left corner: a Mist banner ribbon "BROWSER BREAK" in 14pt mono caps. Title underneath, 32pt: `Health Skillz`.

This slide doubles as the live demo cue card. The artist may design two variants (one for printed deck, one for live use with the URL even more prominent).

### Slide 9 — The chart is bigger than US Core

**Composition.** A central illustration: a cross-section diagram of "the chart" rendered as a stylized iceberg — but tasteful, not literal. The visible tip above the waterline is small and labeled `US Core`. Below the waterline, the iceberg fans out into a sprawling, layered mass labeled with domain tags drawn into the ice itself:

- billing tables (1,286 in Epic)
- claim submissions and denials
- specialty templates: oncology staging, ophthalmology pretesting, IVF cycles, endoscopy findings
- flowsheets, scheduling, internal staff messages
- custom fields, device feeds, imaging payloads

Each domain tag is a hand-lettered label on a small pennant flag. Some pennants carry specific facts in tiny mono type:
- on `oncology` flag: `Flatiron OncoEMR — DoseCalculationHistory: BSA → AUC → final rounded dose`
- on `ophthalmology` flag: `ModMed EMA — 25 pretesting tables, color vision plate-by-plate`
- on `IVF` flag: `nAbleMD — emrcycle: 231 fields, oocyte grading, donor phenotyping`
- on `endoscopy` flag: `gGastro — Finding: 155 fields per polyp`

The waterline itself is the rule between the two halves of the slide. Cobalt above, deep navy/Ink below.

Title top, 36pt: `The chart is bigger than US Core.`

### Slide 10 — EHI Export, the legal answer

**Composition.** A formal, slightly bureaucratic visual joke. Center-left: a stylized illustration of a regulation document — a heavy paper folder labeled `21st Century Cures Act` with a §170.315(b)(10) sticker, a wax seal, and a set of three checkmark requirements stamped onto its cover:

1. ☑ all electronic health information
2. ☑ in a computable format
3. ☑ with public documentation

To the right, in 22pt Ink: `On paper, this is the answer to "the chart is bigger than US Core."`

Below, a single thin Mist rule separating the upper "promise" from a small foreshadowing strip at the bottom: a faint pencil sketch of a fax machine, a clock, and an envelope, each at 30% opacity, hinting at where the story is going. No caption — pure visual setup for Slide 11.

Title top, 36pt: `EHI Export — the legal answer.`

### Slide 11 — EHI Export, the actual workflow

**Composition.** This slide is intentionally heavier — it's the load-bearing reality check. Two-column layout.

Left column (~55%): a hand-drawn comic-strip of four panels in a vertical strip, each panel a single line scene with a Mist gutter between:
1. *Patient at laptop* — clicks "Export My Record" button on a portal. (Caption: *Hospital A — initially had a button.*)
2. *Same portal, button gone* — the button has been replaced by a "Call HIM" instruction. (Caption: *Hospital A — button removed.*)
3. *Patient on phone with HIM* — HIM staffer with a thought bubble: `EHI Export?` (Caption: *Hospital B — HIM hadn't heard of it.*)
4. *Patient receives a stale ZIP file* — labeled `2024_records.zip` with cobwebs. (Caption: *Eventually — a stale, undocumented zip.*)

Right column: three stark statistics, each large, separated by Mist rules:
- `0.0000055%` — Mist below: `of medical-record requests at Epic sites used EHI Export, Dec 2024 – May 2025`
- `25%` — `of vendors describe an export that is essentially just C-CDA`
- `53%` — `of products handling billing don't document it in the export`

Below those, two named-and-shamed examples in smaller type:
- `ARIA CORE (Varian / radiation oncology)` — `registered EHI documentation URL: 404. Never captured by Wayback Machine.`
- `EyeMD (2024 Best in KLAS, ophthalmology)` — `25 generic FHIR resources documented. Zero ophthalmology-specific content.`

Title top, 36pt: `EHI Export — the actual workflow.`

### Slide 12 — Browser break: Request My EHI

**Composition.** Same browser-window treatment as Slide 8. Inside the browser content area, a more elaborate composite: the agent figure, in a small inset frame, holds up a finished fax-ready packet with multiple page tabs visible:
- Cover letter
- Filled RoI form (with a "to me" checkbox marked)
- Vendor-specific appendix (e.g., "If your EHR is Epic, see open.epic.com/EHITables")
- Photo ID page
- Signature page

Below the inset, three step-pills (small rounded rectangles in Cobalt → Amber → Teal): `find request path` → `name the EHI Export requirement` → `build a faxable packet`.

URL in the address bar, mono: `request-my-ehi.joshuamandel.com`.

In the bottom strip, two tight statistics from the RoI survey (181 organizations, 43 states):
- `78.5%` `gave patients an Authorization form when only a 164.524 right-of-access was needed`
- `2 of 474` `forms mentioned EHI Export at all`

Top-left "BROWSER BREAK" ribbon. Title 32pt: `Request My EHI`.

### Slide 13 — Useful bridge; bad end state

**Composition.** A literal bridge illustration. The bridge is rendered hand-drawn, slightly rickety, made of duct-taped fax machines, paper forms, and screen-scrape clickstreams (a creative engineering hazard). It spans a chasm.

On the near side (left, bottom): a patient with an agent figure beside them.
On the far side (right): a sleek API endpoint, drawn as a clean Cobalt portal/door labeled `documented, delegable APIs`.

Across the bridge, the agent figure is mid-stride with a paper fax in its hand. A small Mist label hovers above the bridge: `now`. A second, fainter Cobalt structure is drawn in the sky above the bridge — an idealized clean span, captioned `later`.

Below the illustration, a single line in 24pt Ink centered: `the bridge is the workaround, not the architecture.`

Below that, a smaller pull-quote in Cobalt 16pt with the SMART Health IT attribution in Mist:
> "The standard interface of a certified health IT product should not become an artificial toll booth merely because the actor is automated."
>
> *— SMART Health IT, HTI-5 comment*

Title top, 36pt: `Useful bridge; bad end state.`

The yardstick from Slide 3 reappears in miniature in the lower-right corner — five tiny medallions in a horizontal row at ~30% scale, with a Mist caption: `still scoring poorly on all five.`

### Slide 14 — Messy data, less fatal

**Composition.** A typographically-driven slide. Top half: a horizontal "buffet" of the actual messy formats agents now eat through — drawn as small file/document icons, each with a label in mono and a small fact:

- A TSV file icon: `Epic Clarity — 7,672 tables, 63,121 columns`
- A PDF icon: `Crystal Practice Mgmt — 921-page data dictionary`
- A binary blob icon: `AllegianceMD — CBOR (an IoT wire format)`
- A JS bundle icon: `TRIARQ QSuite — data dictionary embedded in a minified Angular bundle`
- An HTML icon: `12 MB zip of 7,672 HTML files`
- A scanned form icon: `flat PDF, no fields`

Bottom half: a single agent figure on the left, sleeves rolled up, with a small wrench/tool, and a speech-bubble flow:
> "I'll grep the notes, run a query against the TSV, parse the PDF, and cite the source."

Right side of the bottom half, in a Page-tint card: `90 enrichment scripts. 24,000 lines of code. Written by agents during an EHI Export survey of 217 vendors.`

Beneath the card, a smaller line in Mist: `100k-token spec → 25k-token implementer artifact, citations preserved.`

Title top, 36pt: `Messy data, less fatal.`

### Slide 15 — Where consensus still pays

**Composition.** A six-circle "constellation" arranged across the slide — six round nodes in palette colors connected by faint Cobalt threads, suggesting a graph rather than a list. Each node is ~1.6" diameter and contains a single word and a tiny icon:

1. **identity** (Cobalt) — line-drawn fingerprint
2. **authorization & delegation** (Magenta) — handing-off-keys icon
3. **discovery** (Sun) — a magnifier over a directory page
4. **audit & access logs** (Teal) — a small ledger
5. **provenance** (Lime) — a "from → to" arrow chain
6. **stable core resources** (Amber) — a small architectural floor

Below the constellation, in a small Ink banner: `consensus where it pays.`
Below that in Mist: `not every payer policy. not every specialty workflow. not every form.`

Title top, 36pt: `Where consensus still pays.`

### Slide 16 — Agents use whatever surface is there

**Composition.** Top half: a horizontal montage of six "surfaces," each rendered as a small hand-drawn vignette and labeled in mono caps:
- `FHIR APIs` — clean JSON-on-a-screen
- `PORTALS` — a stylized MyChart-shaped login page
- `PDFs` — a folded paper form
- `FORMS` — an HTML form with checkboxes
- `MESSAGES` — an inbox UI
- `SCREENS` — a hand pointing at a UI button (screen automation)

Each vignette is connected by a thin Cobalt line down to the agent figure standing centered below them, looking up at the row of surfaces with a small pleased expression.

Bottom strip: a hand-numbered reality check with the Health Skillz Epic registration story:
- `7,000+ clicks` — `to register one confidential FHIR client across 500 Epic orgs`
- `3,510 clicks per registration` — `with no bulk activation API`
- `"invalid_client"` — *(rendered in mono, magenta)* — `the JWK Set URL marked "Recommended" silently fails when EHR sites can't make outbound HTTPS`

Title top, 36pt: `Agents use whatever surface is there.`

### Slide 17 — The delegation question

**Composition.** Center: a small drawing of a patient handing the agent figure a stylized envelope with a wax seal labeled `permission`. Around them, six speech-bubble labels in different palette colors fan out in a radial arrangement, each posing one possible answer to "what is this agent, legally?":
- `a user?` (Cobalt)
- `an app?` (Amber)
- `a vendor?` (Teal)
- `an "interoperability element"?` (Magenta)
- `a record requestor?` (Sun)
- `something else?` (Lime)

Below the central scene, three small scenario cards in a row, each one a tiny vignette with a one-line caption. These are the *concrete* uses for portable authorization (SMART Permission Tickets):
1. **Public health follow-up.** Hospital files an electronic case report; presents a scoped ticket back for follow-up data on that case ID.
2. **Caregiver across five hospitals.** Adult daughter for elderly mother — one delegation artifact, not five usernames.
3. **5-year research consent.** Long-lived artifact scoped to study data follows the patient across whatever sites they visit.

Title top, 36pt: `The delegation question.`

### Slide 18 — Standardized forms, hidden rules

**Composition.** A stylized illustration of a wall. On one side (left), a clinician with a clipboard fills out a questionnaire. The questionnaire form is *meticulously drawn*, with three field-group sections labeled `CRD`, `DTR`, `PAS`. On the other side (right) of the wall, a payer agent sits at a desk, with a thick book labeled `criteria` lying *open in front of them but turned away from the wall* — the clinician can't see it.

A speech bubble from the clinician: `which of these answers actually matters?`
A speech bubble from the payer-side agent: `(silence)`

Above the wall, a Mist label: `CMS-0057-F — by January 2027`.

Below the illustration, a single line in 22pt Ink: `the questionnaire is standardized; the criteria behind it are not.`

Title top, 36pt: `Standardized forms, hidden rules.`

### Slide 19 — Today: criteria visible only at denial

**Composition.** A four-step horizontal flow taking up the top half of the slide, with numbered Cobalt circle medallions and Mist-rule connectors:
1. `order TMS`
2. `submit PA`
3. `wait` *(this medallion is rendered with a clock face and slightly exaggerated hands — the "wait" step gets visual weight)*
4. `denial` *(this medallion is rendered in Amber instead of Cobalt — it's the only colored disc, drawing the eye)*

Below the flow, a denial-letter illustration: a real-feeling stamped envelope with a quoted denial reason hand-lettered onto the visible page:

> "Trial of aripiprazole does not meet criteria for bipolar depression."

Below that quote, a Mist line: `weeks later — appeal — re-do — the patient is still waiting.`

Bottom-right corner, a small fact-box in Page-tint:
> May 2025 GAO review of 9 MA organizations covering 45% of MA beneficiaries:
> **0 of 8** publicly accessible internal coverage criteria contained all required components.
> None included rationale. None included harm/benefit analysis.

Title top, 36pt: `Today: criteria visible only at denial.`

### Slide 20 — Publish the rule, not the questionnaire

**Composition.** The slide is composed around a single object: an open spec document, drawn carefully, with the title `Premera Medical Policy 2.01.526` hand-lettered on its cover page. The document is rendered open, with the criteria visible:

- adult, moderate–severe depression
- no psychotic / manic / mixed features
- failure of **3 of 8** listed meds *(the 8 names listed beneath in mono, smaller: `lithium, lamotrigine, valproate, quetiapine, lurasidone, cariprazine, lumateperone, olanzapine-fluoxetine`)*
- no contraindications *(seizure d/o, intracranial implants, current substance use, …)*

Beside the document, the agent figure peers in approvingly with a magnifier. A small green badge floats nearby: `MACHINE-READABLE`.

Bottom strip, two short captions in Mist:
- `available before the order — not just at denial.`
- `consensus where it pays: the criteria, not the form fields.`

A tiny URL in mono at the bottom: `premera.com/medicalpolicies/2.01.526.pdf`.

Title top, 36pt: `Publish the rule, not the questionnaire.`

### Slide 21 — What this enables

**Composition.** The slide depicts a three-panel exchange between an agent and a clinician — like a small graphic story.

Panel 1 (left, ~33% width): the agent figure reading the same Premera spec from S20. Caption beneath: `1. agent reads the criteria` (in Cobalt).

Panel 2 (center): the agent now standing inside an EHR-shaped frame, pulling out three med-bottle illustrations, each with a hand-lettered label:
- `lithium — 12 wk, partial`
- `lamotrigine — 16 wk, ineffective`
- `aripiprazole — 10 wk, intolerable`

Caption beneath: `2. agent retrieves evidence` (in Cobalt).

Panel 3 (right): the agent presents a small finding to a clinician. The agent is holding a chart with the three meds and a hand-drawn red circle around `aripiprazole`. A speech bubble from the agent:
> "Aripiprazole isn't on Premera's qualifying list. **2 of 3** trials count. Has the patient had cariprazine, lumateperone, or valproate?"

Caption beneath: `3. agent surfaces the gap` (in Amber — this is the "different from today" beat).

Below all three panels, a single Display 22pt line, centered, Ink:
> the clinician sees this **before** submitting — not weeks after a denial.

A final Mist tagline beneath: `the conversation is short because the criteria were visible.`

Title top, 36pt: `What this enables.`

### Slide 22 — Minimum necessary, turn by turn

**Composition.** A vertical conversation diagram between two agent figures (provider-side, payer-side), shown as a back-and-forth in four short turns:
1. `ask` — provider agent asks one question
2. `fetch` — payer agent or registry returns one answer
3. `cite` — provider agent attaches the source (a tiny FHIR Provenance card)
4. `log` — both agents stamp a receipt slip together

The receipt slip from earlier in the deck reappears here at full size, dropping out of the bottom of the conversation with three printed lines: `asked` / `shared` / `why`. A small Mist line above the receipt: `not a 600-page C-CDA bundle "to be safe."`

Bottom of slide, in Mist 14pt: `September 2025 HL7 Connectathon — agents negotiated targeted evidence for prior auth, referrals, and trial matching.`

Title top, 36pt: `Minimum necessary, turn by turn.`

### Slide 23 — Near-term

**Composition.** A small extension of the SMART-style timeline rail from S5, but zoomed in on 2026 → 2029. The rail occupies the middle band of the slide. Five colored discs along the rail, each with a hand-lettered note above:

- 2026 (Cobalt): `US Core used more completely`
- 2027 (Amber): `full-EHI requests automated end-to-end`
- 2027 (Teal): `agents on APIs + portals + documents in production`
- 2028 (Magenta): `COIN pilots — prior auth, referrals, registries, public health`
- 2029 (Sun): `delegation fights play out — HTI-5 final-rule litigation, IB enforcement`

Below the rail, in 16pt Mist, an honest disclaimer: `near-term, not a ten-year forecast.`

Title top, 36pt: `Near-term.`

### Slide 24 — What to ask for

**Composition.** Three columns, one per audience role. Each column is headed by a small icon medallion and a role label, with three short asks beneath in 16pt Ink. Bullets are not used — each ask is a small "card" with a Cobalt left-edge rule.

- **Regulators** (icon: a stylized capitol dome)
  - patient-facing full-EHI API in HTI-6
  - require sample exports + machine-readable docs
  - require publication of detailed payer adjudication criteria — building on Colorado §10-16-112.5 and the Illinois Prior Authorization Reform Act

- **Vendors** (icon: a stylized server cabinet with a small heart)
  - automate complete-EHI requests at the patient API layer
  - human-readable PDF adjuncts to TSV exports
  - patient-readable access logs as a default
  - treat agents as a predictable class of clients, not surprise attackers
  - fix per-org developer traps: silent `invalid_client`, JWK Set URL recommendations that fail, EC-key rejection at org level, .NET serialization mangling

- **Clinicians + informaticists** (icon: a stylized stethoscope curving into a small chart)
  - tools that surface coverage gaps before the order
  - demand auditability and source visibility
  - help define where human judgment belongs

Title top, 36pt: `What to ask for.`

### Slide 25 — Without special effort

**Composition.** The closing triad. Three large color blocks across the slide, full bleed top-to-bottom, each block holding one proposition. The blocks are framed minimally — color rules along their inner edges, generous Page-tint backgrounds.

- **Block 1 — Cobalt.** Title `core data` 32pt; body `keep improving` 22pt. Below the body, a tiny callback to S7's medallion grid, all medallions now lit/full color.
- **Block 2 — Amber.** Title `complete data` 32pt; body `automate access` 22pt. Below the body, a tiny callback to S11's stale-zip illustration, but redrawn fresh and clean — the zip is now timestamped today.
- **Block 3 — Teal.** Title `delegated work` 32pt; body `trust + receipts` 22pt. Below the body, the receipt motif from S22, now full-color.

Title strip top of slide, centered, 40pt Ink: `Without special effort.`

In the deep bottom margin, the **five-point yardstick** from S3 reappears one more time — but now three of the five medallions are crossed out with a clean Cobalt stroke (`vendor contact`, `custom contract`, `fax`), one is half-faded (`human queue`), and one (`guesswork`) is left alone. A small caption in Mist: `where we are. and where we still are.`

### Slide 26 — Links

**Composition.** Clean utility slide. Eight links in a tidy two-column grid, each link with a small line-icon to its left and the URL in mono. Optional: a single QR code centered at the bottom that links to the deck PDF or repo.

Left column:
- 🌟 `Health Skillz` — `health-skillz.joshuamandel.com`
- 📨 `Request My EHI` — `request-my-ehi.joshuamandel.com`
- 📊 `EHI Export analysis (217 vendors graded)` — `joshuamandel.com/ehi-export-analysis/`
- 📖 `EHI Living Manual` — `joshuamandel.com/ehi-living-manual`

Right column:
- 💬 `Banterop / COIN experiments` — `banterop.fhir.me`
- 🔔 `FHIR Subscriptions broker demo` — `joshuamandel.com/cms-fhir-subscriptions-broker/`
- 📋 `Premera 2.01.526 (TMS for bipolar depression)` — `premera.com/medicalpolicies/2.01.526.pdf`
- 🪪 `SMART Health Check-in demo` — `joshuamandel.com/smart-health-checkin-demo`

(The icon style for this slide should match the deck's two-tone iconography — emoji shown above are placeholders for the designer's drawings.)

A bottom Mist line, centered: `thanks — questions, please.`

Title top, 36pt: `Links.`

---

## 3. Production notes for the designer

- **Treat the SMART Evolution image as anchor.** The deck doesn't need to literally include it, but the visual feeling — multi-color milestones along a timeline, friendly hand-drawn vignettes, generous whitespace, palette warmth — should be unmistakable.
- **Resist corporate clean.** The slides should look like they came from someone who has actually used the products being discussed. Hand-drawn warmth, slightly imperfect lines, real screenshots inside browser frames, real quoted denial language. If a slide looks like a generic SaaS keynote, it's wrong.
- **Treat the recurring motifs (yardstick, receipt slip, agent figure, three-color triad) as a memory aid for the audience.** Their reappearances across the deck are the structure the audience holds onto.
- **The TMS / Premera example deserves real care** (Slides 19–21). Of all the content in the deck, this is the example the audience will most likely argue with afterward. Diagrams should be precise enough that a psychiatrist in the audience could fact-check them on the slide.
- **Two slides require live screen capture moments** (S8, S12). Design printable variants for the deck PDF, and live-presentation variants where the URL is enormous and the content is mostly placeholder ("we're going to look at this in the browser").
- **Page numbering and the bottom-left tagline** (`without special effort`) should run on every slide except S1 and S26 — a quiet visual thread.
- **Final hand-off.** Designer should produce: the editable source (Figma / Affinity / Illustrator), a fully-built `.pptx` for live presentation (so Josh can advance with a clicker), and a print-ready PDF.

— end —
