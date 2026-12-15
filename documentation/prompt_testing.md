# Prompt Testing — AI Website Copy Generator

## Method
On 15 December 2026, this assistant applied the master prompt to three fictional business briefs, replacing its brief placeholder with each input. The outputs below were generated in these runs and reviewed against the rubric. This is a session-level prompt run and editorial review, not an external API benchmark.

Each dimension scores 0 (not met), 1 (partly met), or 2 (met). Maximum 12.
- Clarity: scannable and understandable.
- Relevance: matches audience, business and goal.
- Originality: specific language with limited generic phrasing.
- CTA effectiveness: clear action suited to the goal.
- Completeness: hero, value proposition, About, services or programs, benefits, CTAs, contact and SEO.
- Factual fidelity: supplied facts only; unknowns omitted or marked.

## Test 1 — Salon: GlowUp Salon
**Input:** Fictional hair and beauty salon in Pune for adults. Services: haircuts and styling, colouring, treatments, manicure and pedicure, event makeup. Differentiators: welcoming experience, preference consultation, variety of services. Warm, confident, modern voice. Goal: service enquiry or appointment booking. No phone, email, address, hours, prices or booking link.
**Generated output:** Full response is retained in [input](../examples/input.md) and [output](../examples/output.md). It includes hero, value proposition, About, all five services, benefits, CTAs, contact placeholders and SEO.
**Scores:** Clarity 2; relevance 2; originality 1; CTA 2; completeness 2; factual fidelity 2. **11/12.** Scannable and complete. Some salon phrases are familiar. Enquiry is clear; contact details are not invented.

## Test 2 — Cafe: Corner Cup Cafe
**Input:** Fictional Mysuru cafe for college students and remote workers. Menu: filter coffee, masala chai, buns, sandwiches, millet cookies. Window seating for quiet work; buns baked daily. Warm, lightly playful voice. Goal: visit or menu enquiry. No address, hours, prices, Wi-Fi or contact details.
**Generated output:**
### Hero
**A little pause, brewed just right.** Filter coffee, masala chai and a freshly baked bun at Corner Cup Cafe in Mysuru. Find a window seat and make room for a good break.
**CTA:** Explore the menu | Plan a visit

### Value proposition
Comforting drinks, easy bites and a quieter seat between classes or work sessions.

### About
A relaxed neighbourhood cafe for a break between lectures or away from your screen. Choose a drink and a bite at your own pace.

### Menu and services
- Filter coffee: a familiar South Indian favourite.
- Masala chai: a warmly spiced cup.
- Buns: baked daily at the cafe.
- Sandwiches: a light meal option.
- Millet cookies: a crisp treat with your drink.

### Benefits
- Window seating for a quieter work or study session.
- Drinks, light bites and something sweet.
- Daily baked buns to pair with your cup.

### Calls to action
Visit Corner Cup Cafe. **CTA:** Plan your visit. Ask about the menu. **CTA:** Send a menu enquiry.

### Contact
Corner Cup Cafe — Mysuru. Address: [Add confirmed address]. Phone or email: [Add preferred contact]. Hours: [Add confirmed hours].

### SEO
**Title:** Corner Cup Cafe | Coffee and Cafe in Mysuru
**Description:** Filter coffee, masala chai, daily baked buns, sandwiches and millet cookies, with window seating for a quieter break.

**Scores:** Clarity 2; relevance 2; originality 2; CTA 2; completeness 2; factual fidelity 2. **12/12.** Audience, menu and seating inform the copy. Visit and enquiry actions are clear. No Wi-Fi, prices, dietary guarantees or hours are claimed.

## Test 3 — Coaching centre: Stepwise Learning Centre
**Input:** Fictional in-person Nashik centre for grades 8–10 teaching maths and science. Groups capped at eight; weekly doubt-clearing; monthly parent progress notes. Supportive, clear voice. Goal: invite trial-class enquiries. No scores, success rates, tutor qualifications, fees, schedule or contact details.
**Generated output:**
### Hero
**A clearer next step in maths and science.** Stepwise Learning Centre supports grades 8–10 through small-group learning, weekly doubt-clearing and regular family updates.
**CTA:** Ask about a trial class

### Value proposition
Focused subject support with room for questions and a steady way for families to follow progress.

### About
Students work through maths and science with guidance in a small-group setting. Weekly doubt-clearing revisits questions; monthly notes keep parents informed.

### Programs
- Mathematics and science coaching in person for grades 8–10.
- Weekly doubt-clearing sessions.
- Small groups limited to eight students.

### Benefits
- A small class setting where students can raise questions.
- Weekly time to clear doubts.
- Monthly progress notes for parents.

### Calls to action
Ask whether a trial class is available and confirm schedule and fees. **CTA:** Enquire about a trial class.

### Contact
Stepwise Learning Centre — Nashik. Address: [Add confirmed address]. Phone or email: [Add preferred contact]. Schedule and fees: [Confirm with the centre].

### SEO
**Title:** Stepwise Learning Centre | Maths and Science Coaching in Nashik
**Description:** In-person maths and science coaching for grades 8–10 in Nashik, groups up to eight, weekly doubt-clearing and monthly parent progress notes.

**Scores:** Clarity 2; relevance 2; originality 1; CTA 2; completeness 2; factual fidelity 2. **11/12.** Audience and format are explicit; trial enquiry is actionable and requests confirmation of logistics. Some education phrasing is conventional. No results or credentials are invented.

## Prompt review
The first prompt version did not explicitly require headings to identify each section. It was improved to require clear headings, separate requested sections, and visibly labelled CTAs. The three outputs above were generated against that revised instruction in this session and include the requested sections. No further weakness appeared. Scores are editorial judgments for these examples, not validated metrics. Businesses are fictional; verify all details before real-world publication.
