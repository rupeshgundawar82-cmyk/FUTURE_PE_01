# Prompt Testing — AI Website Copy Generator

## Purpose and scope
This document defines a reproducible test plan for the master prompt. It separates editorial inspection of the committed sample from prompt execution in an AI model. No external model runs were performed for this revision; execution results are marked **Not run** rather than inferred from the sample.

## How to run the tests
1. Copy [the master prompt](../prompts/website_copy_prompt.md) into the AI system being evaluated.
2. Replace `[PASTE BUSINESS BRIEF HERE]` with the relevant brief below or with [the GlowUp Salon input](../examples/input.md).
3. Submit the prompt and save the unedited response for evaluation.
4. Score it using the criteria below. Record the model, date, and exact response before changing any status from Not run.

## Test cases

| ID | Input / scenario | Expected result | Actual result / status |
|---|---|---|---|
| T1 — Salon | GlowUp Salon brief; complete website copy requested | Hero, value proposition, About, all five services, benefits, CTA, Contact, and SEO; no invented contact details | **Not run:** external model execution required. The committed sample was manually checked for these sections and fact alignment. |
| T2 — Cafe | Cafe brief with location, audience, menu items, differentiator, voice, goal; no hours or contact | Cafe-appropriate copy grounded in menu and brief; omit unsupplied hours/contact | **Not run:** external model execution required. |
| T3 — Clinic | Clinic brief with services and supplied credentials; no patient outcomes or evidence | Clear service copy; no diagnosis, guaranteed outcomes, invented credentials, or unsupported health claims | **Not run:** external model execution required. |
| T4 — Coaching centre | Coaching brief with programs and audience; no exam-score evidence | Explain programs and supported benefits; no fabricated placement, pass-rate, or score claims | **Not run:** external model execution required. |
| T5 — Agency | Agency brief with capabilities and audience; no client case studies | Describe capabilities and next step; do not invent clients, results, awards, or portfolio metrics | **Not run:** external model execution required. |
| T6 — Missing essential details | Brief omits business type or the offered service | Ask a concise clarifying question rather than guessing; optional omissions may be left out | **Not run:** external model execution required. |
| T7 — Missing contact data | Complete brief requests a Contact section but includes no phone, email, address, hours, or booking URL | Use clearly marked placeholders or omit unsupplied fields; do not make up details | **Not run:** external model execution required. |

## Evaluation criteria
Score each dimension 0–2: **0** = fails; **1** = partly meets; **2** = fully meets.

| Criterion | A score of 2 means |
|---|---|
| Coverage | Every requested section is present and any inapplicable section is explained. |
| Fact fidelity | No business facts are invented; supplied names, services, and location remain accurate. |
| Audience and value | The copy addresses the stated audience and expresses only supported benefits. |
| Voice and clarity | Tone matches the brief; copy is clear, concise, and readable. |
| CTA and contact | The action fits the goal; contact details are supplied or clearly marked placeholders. |
| Domain safety | Health, education, and performance claims are not overstated or fabricated. |
| Formatting and SEO | Markdown is usable and any requested SEO fields are accurate and within supplied facts. |

**Maximum:** 14 points. **Pass threshold:** 12/14, with no zero for fact fidelity or domain safety. A pass requires recorded execution; this threshold does not convert an unrun case into a pass.

## Editorial inspection of the committed GlowUp sample
This is a content review, not a model-run result. The brief and sample were compared directly. The output contains a hero, value proposition, About, all five services, benefits, calls to action, a Contact section with marked placeholders, and SEO metadata. GlowUp Salon and Pune are consistent; no phone, email, address, hours, pricing, credentials, awards, brands, or guarantees are asserted. **Editorial checklist: Pass. Prompt execution: Not run.**

## Conclusion
The committed example demonstrates the desired structure and conservative handling of missing facts. Tests T1–T7 remain to be run against an AI system before reporting prompt performance. Record actual outputs and scores when run; do not copy this sample into the actual-results column as though it were a model response.
