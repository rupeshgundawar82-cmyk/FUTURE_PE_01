# AI Website Copy Generator

A prompt engineering project for creating audience-focused website copy for local businesses. The reusable prompt supports salons, cafes and restaurants, clinics, coaching centres, and agencies. The worked example uses fictional GlowUp Salon in Pune.

## Objectives
- Convert a structured business brief into organized website copy.
- Keep claims aligned with supplied facts, audience and voice.
- Include clear next steps and mark missing details.
- Evaluate section coverage, clarity, relevance, originality, CTA effectiveness, completeness and factual fidelity.

## Repository structure
- README.md — project overview, usage and current test status
- prompts/website_copy_prompt.md — reusable master prompt
- examples/input.md — tested fictional GlowUp Salon brief
- examples/output.md — matching salon copy generated in the test run
- documentation/prompt_testing.md — three briefs, generated copy, scores and observations
- screenshots/README.md — guidance for future screenshot evidence

## Use the prompt
1. Copy the master prompt into an AI system.
2. Replace its business brief placeholder with verified details: business type, location, audience, offers, differentiators, voice, goal and requested sections.
3. Answer clarifying questions about essential missing facts; optional unknowns can remain blank.
4. Review all claims and contact details against the brief. Replace placeholders with confirmed information before publication.

## Prompt testing status
Three prompt runs were completed in this assistant session on 15 December 2026 using fictional briefs for a salon, cafe and coaching centre. Rubric scores: GlowUp Salon 11/12, Corner Cup Cafe 12/12, Stepwise Learning Centre 11/12. The cafe and coaching outputs and evaluations are in [prompt_testing.md](documentation/prompt_testing.md); the salon input and output are paired in [input.md](examples/input.md) and [output.md](examples/output.md).

The test exposed ambiguity around section headings. The master prompt was updated to require explicit headings and labelled calls to action, then the three outputs were reviewed against that instruction. These are session-based generations and editorial rubric scores, not an external API benchmark or independent validation. All businesses are fictional. See the testing document for full briefs, outputs, scoring basis and limitations.

## Scope and internship
This repository contains prompt and Markdown examples, not a live website or verified claims about real businesses. No screenshots are currently included.
Future Interns · Prompt Engineering · AI Website Copy Generator
