# Without Special Effort — Deck Outline

A content brief for the HCILS talk. Each slide gets a **purpose** (one line on what the slide is doing) and **content** (the specific facts, examples, and language the slide will use). Layout, titles, and wording are for the designer.

The recurring yardstick across the talk: *can a patient-authorized app or agent do this without a personal vendor contact, a custom contract, a fax, a human queue, or guesswork?*

---

## Arc 1 — Setup

### Slide 1 — Title

**Purpose:** Open.
**Content:** *Without Special Effort: health data access, APIs, and agents.* Josh C. Mandel, MD. Harvard Clinical Informatics Lecture Series, May 12, 2026. Tagline: then / now / next.

### Slide 2 — Ten years in

**Purpose:** Compress the talk's three claims into one frame the audience will track for the rest of the hour.
**Content:** Three cards, equally weighted.
- *core data shipped* — SMART/FHIR/US Core deployed in production at every major EHR; US Core APIs are reachable today.
- *complete data still hard* — 217 certified EHR product families graded on EHI Export documentation; median grade D; ~25% described an export that is essentially just C-CDA; 53% of products that handle billing don't document it in the export.
- *agents arriving* — Health Skillz fetches a real US Core dataset into an AI assistant via SMART on FHIR; Banterop and the September 2025 HL7 Connectathon proved agent-to-agent prior-auth and referral conversations work today.

### Slide 3 — A working test

**Purpose:** Hand the audience the yardstick they will see again.
**Content:** State the test plainly. A patient-authorized app or agent should be able to do real work *without* (a) a personal vendor contact, (b) a one-off contract or BAA negotiation, (c) a fax machine, (d) a human queue / weeks of waiting, (e) guesswork about formats or rules.

---

## Arc 2 — The decade we got

### Slide 4 — 2016: getting data was the project

**Purpose:** Anchor how recent the floor is.
**Content:** Around 2015–2016: SMART on FHIR demos at Boston Children's and Duke, the Argonaut Project bootstrapping, ONC certification rules in flight. Real production deployment of standards-based REST APIs across major EHRs was not yet a market reality. The basic question was "can an app get clinical data at all?"

### Slide 5 — How we got here

**Purpose:** Tell the story of how the floor was built.
**Content:** A timeline from ~2016 to today. Load-bearing events: SMART App Launch becoming the common pattern (Epic, Cerner/Oracle, Meditech, athenahealth); FHIR resources stabilizing through R4; US Core publishing as the shared minimum; ONC certification (b)(10), (g)(7)–(g)(10) criteria; CMS / ONC information-blocking rules creating deployment pressure; the 21st Century Cures Act mandating "without special effort" access. Standards alone didn't ship this. Standards + regulation + implementation feedback did.

### Slide 6 — Why each ingredient mattered

**Purpose:** Name the four pieces explicitly so they can be referenced later.
**Content:** Four cards.
- *OAuth-based launch* — apps get a reusable authorization shape; patients sign in once at the portal.
- *FHIR REST + resources* — a shippable API form with shared resource shapes (Patient, Observation, MedicationRequest, DocumentReference, etc.).
- *US Core* — a shared U.S. minimum that turned multi-site apps from research projects into product capabilities.
- *Certification + information blocking* — turned the standards into deployed infrastructure.

### Slide 7 — Core data: shipped and underused

**Purpose:** Acknowledge the floor and immediately set up that most apps don't even use what's already there.
**Content:** Two columns.
- *available* — through US Core today: meds, labs, problems, allergies, vitals, encounters, immunizations, procedures, documents, and clinical notes (where supported).
- *typically used by apps* — meds + labs. Many production apps query a fraction of US Core. Notes are reachable but rarely fetched. The near-term opportunity is partly boring: query more of the floor.

### Slide 8 — Browser break: Health Skillz

**Purpose:** Make the floor concrete with a working tool the audience can use after the talk.
**Content:** Live demo. URL: `https://health-skillz.joshuamandel.com/`. The story: when Anthropic's TEFCA-based health connector failed for Josh (RLS returned no matches in his home state, multiple portal logins still required, "forever spinners," missing clinical note text in the resulting manifest), he built Health Skillz on SMART on FHIR in a weekend. It connects to the patient portal, fetches the full US Core dataset including clinical notes, encrypts everything end-to-end (the Health Skillz server never sees plaintext), and hands the data to Claude as a Skill. Today supports Epic; the protocol is portable. The demo's claim: the deployed floor is enough to support a useful patient-facing AI tool today, no intermediaries.

---

## Arc 3 — The complete-data gap

### Slide 9 — The chart is bigger than US Core

**Purpose:** Pivot from "the floor is real" to "and it isn't the whole record."
**Content:** A representative inventory of what sits *outside* the patient-facing FHIR API surface:
- billing tables (Epic exports 1,286 billing/RCM tables with 12,367 columns; Greenway's CFBClaimInfo has 435 fields)
- claim submissions and denial history
- specialty templates: oncology staging and chemo regimens (Flatiron OncoEMR's DoseCalculationHistory), ophthalmology (ModMed EMA's 25 pretesting tables, color vision plate-by-plate), endoscopy (gGastro's 155-field Finding table), IVF (nAbleMD's 30 IVF entities, 231-field emrcycle table)
- flowsheets, scheduling and operational timestamps, internal staff messages, custom forms, device feeds, imaging payloads.
The chart is bigger than US Core.

### Slide 10 — EHI Export, the legal answer

**Purpose:** Name the regulatory mechanism that exists for complete access.
**Content:** Under §170.315(b)(10), every certified EHR must export *all* of a patient's electronic health information — everything stored — in a computable format with public documentation. This is the patient-rights backstop the 21st Century Cures Act guaranteed. On paper this is the answer to "the chart is bigger than US Core."

### Slide 11 — EHI Export, the actual workflow

**Purpose:** Show the gap between the legal right and the lived workflow.
**Content:** Across 217 certified product families, the median EHI Export documentation grade is D. About 25% of vendors describe an export that is essentially just a C-CDA clinical summary relabeled. Of the 190 products in the cohort that handle billing, 100 do not document its inclusion. Specific examples: ARIA CORE (Varian, dominant US radiation oncology) — registered EHI documentation URL returns 404 and has never been captured by the Wayback Machine. EyeMD (2024 Best in KLAS for ophthalmology) — documentation describes 25 generic FHIR resources with no ophthalmology-specific content. EndoVault — stores HD images, 4K video, polyp characteristics; export documentation mentions no endoscopy content. Josh's own experience: at Hospital A the patient portal initially had an "Export My Record" button which was later removed; at Hospital B, HIM staff hadn't heard of EHI Export and the request had to be educated through manually. Epic reported only 0.0000055% of medical-record requests used EHI Export between Dec 2024 and May 2025 — a "nobody uses it" stat that reflects the broken workflow, not lack of need. The legal right exists; the workflow is fax, wait, and a stale zip.

### Slide 12 — Browser break: Request My EHI

**Purpose:** Show how an agent can collapse the friction in today's EHI workflow.
**Content:** Live demo. URL: `https://request-my-ehi.joshuamandel.com/`. Patient names a provider; the skill identifies the EHR vendor (web search + the open EHI Export vendor database covering 217 product families); finds the provider's medical-records request form; transcribes flat or scanned PDFs to fillable; fills patient details with a "to me" recipient; collects an electronic signature and photo ID on a single mobile-friendly page; generates a vendor-specific appendix that cites the (b)(10) requirement and points the provider's HIM team at the right documentation URL (e.g., open.epic.com/EHITables for Epic; athenahealth's data export docs for athena); produces a faxable submission package. The skill exists because the underlying RoI process is broken: across 181 organizations in 43 states, 78.5% gave patients a Section 164.508 Authorization form (designed for third-party releases) when a 164.524 right-of-access request was legally needed; only 26.5% offered a fillable PDF; only 2 of 474 forms mentioned EHI Export. *This demo should not need to exist. It's a bridge.*

### Slide 13 — Useful bridge; bad end state

**Purpose:** Land the philosophical point that closes Arc 3.
**Content:** The bridge: agents work on the surfaces that exist — patient portals, PDFs, fax forms, exported TSVs, clickstreams. The architecture: real APIs that are documented, delegable, and patient-accountable, so the bridge can come down. The policy point: HTI-5 explicitly broadened information-blocking definitions of "access" and "use" to include "automation technologies such as robotic process automation and autonomous artificial intelligence systems" — but the Licensing Exception (§ 171.303) creates an opening for vendors to call the standard interface an "interoperability element" subject to fees the moment a bot uses it. As the SMART Health IT team put it in HTI-5 comments: *"The standard interface of a certified health IT product should not become an artificial toll booth merely because the actor is automated."*

---

## Arc 4 — How AI changes the strategy

### Slide 14 — Messy data, less fatal

**Purpose:** Make the cost-curve change concrete so the audience sees why standards strategy shifts.
**Content:** Schema-first integration is no longer the only path. Real examples from the EHI Export survey: AI agents read Epic's 7,672 Clarity tables in TSV; Crystal Practice Management's 921-page data dictionary; AllegianceMD's CBOR binary format (an IoT wire format chosen for health data export); TRIARQ QSuite's data dictionary embedded in a minified Angular bundle. Agents wrote 90 enrichment scripts totaling 24,000 lines of code to parse this. Separately: a 100k-token OpenID Federation spec compressed to a 25k-token implementer artifact while preserving full citations. Specs that produce disagreement when independent AI implementations are run against them are pointers to ambiguity that human editors should tighten. Agents parse, search, cite, and ask when unsure. The cost of "messy" dropped a lot.

### Slide 15 — Where consensus still pays

**Purpose:** Tell the audience where standards work still earns its slowness.
**Content:** Six chips, each load-bearing across every counterparty:
- identity
- authorization and delegation
- discovery (endpoints, brands, criteria)
- audit and access logs
- provenance
- a stable core resource set (US Core, US Core for FHIR R6 transitions)

Standards are *not* the right tool for trying to model every payer policy, every specialty workflow, and every local form. Consensus shifts to where it pays.

### Slide 16 — Agents use whatever surface is there

**Purpose:** Show that agent action isn't theoretical and isn't only on APIs.
**Content:** Six chips: FHIR APIs / patient and provider portals / PDFs and forms / secure messages / fax workflows / clickstreams and screen automation. Each surface has different security, audit, and reliability properties. Concrete grounding: the Health Skillz Epic registration journey — 7,000+ clicks to register a confidential FHIR client across ~500 organizations; the JWK Set URL marked "Recommended" in Epic's portal silently fails at sites whose servers can't make outbound HTTPS requests, returning only `invalid_client` with a null error description. The "next phase" isn't "API-only." It's "use whatever surface is authorized" — and fight the regulatory and operational toll booths that get put up.

### Slide 17 — The delegation question

**Purpose:** Surface the unsettled legal/policy fight before the prior-auth deep dive.
**Content:** When a patient authorizes an agent to act on their behalf, what is that agent legally? A user? An app subject to vendor terms? A "vendor" itself? An "interoperability element" subject to fees under HTI-5? A record requestor under HIPAA? Concrete scenarios where portable, machine-readable authorization (SMART Permission Tickets, Argonaut 2026) would change the answer:
- A public health agency files an electronic case report and presents a scoped permission ticket back to the hospital for follow-up data on that case ID — no fax tree, no separate BAA per investigation.
- An adult daughter is the verified designated representative for her elderly mother and presents one delegation artifact across five hospitals, instead of five usernames, five reset flows.
- A research consent generates a long-lived artifact scoped to study data; the app retrieves cardiac data over the next five years across whatever sites the patient visits.

The delegation question determines whether "without special effort" survives contact with information-blocking exceptions.

---

## Arc 5 — Prior auth as the stress test

### Slide 18 — Standardized forms, hidden rules

**Purpose:** Name the current Da Vinci-shaped prior-auth stack and the gap inside it.
**Content:** The stack mandated under CMS-0057-F by January 2027:
- *CRD* — coverage requirements at order time
- *DTR* — questionnaire to fill
- *PAS* — submission transport

The questionnaire is standardized; the criteria behind it are not. The provider doesn't see the rule — they see the fields the payer says to fill in. CRD/DTR/PAS keep all the burden on the provider's side of the wall.

### Slide 19 — Today: criteria visible only at denial

**Purpose:** Show the lived consequence of hidden rules so the next slide's flip lands.
**Content:** Today's path: order → submit PA → wait → denial citing a criterion the provider couldn't see in advance. Concrete example from Aetna CPB 0236 (spinal imaging): the public Layer 1 policy says "trial of conservative therapy" with a footnote (NSAIDs, muscle relaxants, moderate activity). The Layer 2 adjudication rules are not public — they specify *prescription-strength* NSAIDs at specific doses, four-week minimums, AND/OR Boolean logic, and what counts as documentation. A patient who tried OTC ibuprofen for 10 days meets the public footnote and fails adjudication. The denial arrives weeks later; the patient is still waiting. In a May 2025 GAO review of nine MA organizations covering 45% of MA beneficiaries, 0 of 8 publicly accessible internal coverage criteria contained all required components (none included the rationale; none included the harm/benefit analysis). CMS proposed concrete website requirements in CY2026 rulemaking and then deferred them.

### Slide 20 — Publish the rule, not the questionnaire

**Purpose:** Make the central reform claim with a real coverage policy.
**Content:** Premera Medical Policy 2.01.526 — TMS for bipolar depression. Adult; moderate-to-severe depression; no psychotic/manic/mixed features; failure of 3 of 8 specifically listed medications (lithium, lamotrigine, valproate, quetiapine, lurasidone, cariprazine, lumateperone, olanzapine-fluoxetine); no contraindications (seizure d/o, intracranial implants, current substance use, …). These criteria should be machine-readable, inspectable, and available *before* the order is placed — not visible only at denial. Consensus where it pays is the criteria, not the form fields. State precedents: Colorado §10-16-112.5 (2024) requires carriers to post current PA requirements *including written clinical review criteria* and annual approval/denial data. Illinois Prior Authorization Reform Act requires publication of "any PA requirements, *including the written clinical review criteria*."

### Slide 21 — What this enables

**Purpose:** Show the agent doing something the form-mandate path can't.
**Content:** A three-step flow grounded in the same TMS policy.
1. *Agent reads criteria* — before the order is placed, the agent has Premera 2.01.526 in hand.
2. *Agent retrieves evidence* — patient David Lee has tried lithium (12 weeks, partial response), lamotrigine (16 weeks, ineffective), and aripiprazole (10 weeks, intolerable side effects). Two on Premera's qualifying list, one not.
3. *Agent surfaces the gap* — "Aripiprazole isn't on this payer's qualifying list. 2 of 3 trials count. Has the patient had cariprazine, lumateperone, or valproate?"

The clinician sees this *before* submitting, not weeks later at denial. The conversation is short because the criteria were visible.

---

## Arc 6 — Close

### Slide 22 — Minimum necessary, turn by turn

**Purpose:** Generalize the prior-auth example to a reusable interaction shape.
**Content:** Four bullets describing the conversational shape that comes out of Arc 5: ask one question; fetch one answer; attach the source (FHIR Provenance, document reference, or note quote); log the exchange (immutable receipt). This replaces the current default of over-sharing huge C-CDAs or chart bundles "to be safe" — over-sharing as a privacy failure, not just an efficiency one. Demonstrated in the September 2025 HL7 Connectathon Conversational Interoperability track: agents negotiated targeted evidence for prior auth (Adalimumab/RA/MTX duration), referrals (NPPES verification, EHR-side patient creation), and clinical trial matching (T2DM HbA1c with human-in-the-loop), each producing a short, auditable receipt trail.

### Slide 23 — Near-term, what's coming

**Purpose:** Give a near-term forward-look without forecasting a decade.
**Content:** Five plausible developments in the next few years:
- US Core gets used more completely (boring but real — most apps still query a fraction).
- Full-EHI requests get automated end-to-end, with patient-facing APIs as the goal post.
- Agents operate across APIs, portals, and documents in production (Anthropic's Claude for Healthcare, Codex/OpenAI connectors, plus solo-developer skills like Health Skillz and Request My EHI).
- COIN-style pilots show up in specific workflows: prior auth, referrals, registries, public health follow-up.
- The delegation fight (Slide 17) plays out in HTI-5 final-rule litigation, payer / vendor contract negotiations, and information-blocking enforcement actions.

### Slide 24 — What to ask for

**Purpose:** Translate the talk into actionable asks.
**Content:** A list addressed across actors:
- *Regulators:* require a patient-facing full-EHI API (HTI-6); preserve Real World Testing for (b)(10); require sample exports and machine-readable documentation; clarify that authorized automation is not information blocking simply because it is automated; require publication of detailed payer adjudication criteria, building on Colorado/Illinois precedent.
- *Vendors:* automate complete-EHI requests at the patient API layer; provide human-readable PDF adjuncts to TSV exports; expose patient-readable access logs as a default; treat agents as a predictable class of clients, not as surprise attackers; fix per-org developer-experience traps (silent invalid_client, JWK Set URL recommendations that don't work, .NET serialization mangling, EC keys accepted at app level then rejected per-org).
- *Clinicians and informaticists:* push for tools that surface coverage gaps before the order; demand auditability and source visibility; help define where human judgment belongs.

### Slide 25 — Without special effort

**Purpose:** Land the closing triad that mirrors the title.
**Content:** Three propositions that compress the whole talk:
- *core data — keep improving* (the floor is real but underused).
- *complete data — automate access* (the legal right needs an automatable workflow; messy beats unavailable).
- *delegated work — trust + receipts* (agents acting for patients and clinicians need authorization, audit, and accountability rails).

This is the slide that should still make sense to someone who walks in late.

### Slide 26 — Links

**Purpose:** Send people somewhere they can act.
**Content:**
- Health Skillz — `https://health-skillz.joshuamandel.com/`
- Request My EHI — `https://request-my-ehi.joshuamandel.com/`
- EHI Export analysis (217 product families graded) — `https://joshuamandel.com/ehi-export-analysis/`
- EHI Living Manual — `https://joshuamandel.com/ehi-living-manual`
- Banterop / COIN experiments — `https://banterop.fhir.me/`
- FHIR Subscriptions broker demo — `https://joshuamandel.com/cms-fhir-subscriptions-broker/`
- Premera 2.01.526 — `https://www.premera.com/medicalpolicies/2.01.526.pdf`
- SMART Health Check-in demo — `https://joshuamandel.com/smart-health-checkin-demo`

Optional: QR code linking to the deck.

---

## Notes for the designer

- Audience is clinical informatics fellows and faculty. They know what FHIR, US Core, EHRs, prior auth, Da Vinci, and CMS-0057 are. Don't waste slide real estate on definitions.
- Slides should be **speaker support**, not the talk track. Titles + a small number of anchors per slide; the speaker carries the prose.
- Two slides (8 and 12) are live browser breaks. Treat those as visual placeholders with the URL prominent.
- The recurring "without special effort" yardstick from Slide 3 should feel like the same shape every time it returns (Slides 13, 22, 25).
- Color-code the three propositions from Slide 2 (core data / complete data / delegated work) so the audience tracks which arc they're in. The closing triad on Slide 25 should reuse those three colors.
- Where a slide cites a specific number or example (Premera 2.01.526, 78.5% of forms, 7,672 Clarity tables, 0.0000055%), put it on the slide — these are the audience's hooks.
