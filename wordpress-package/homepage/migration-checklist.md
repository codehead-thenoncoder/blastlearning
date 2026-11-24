# Migration & QA Checklist — Blast Learning Homepage Redesign

## 1. Structural & Layout Requirements

- [x] **Section Order Verified (Frame 07 & Change Brief)**:
  1. Hero (`#bh-hero`)
  2. Proof Stats Row (`#bh-stats`)
  3. Four Ways to Start Every Session (`#bh-four-ways`) [NEW]
  4. Bring Your Material in Whatever Form You Have It (`#bh-bring-material`) [NEW]
  5. NEP 2020 (`#bh-nep-2020`)
  6. Four Learning Principles / The Method (`#bh-method`)
  7. Science of Learning (`#bh-science`)
  8. Features (`#bh-features`)
  9. Observed Evidence / Testimonials (`#bh-testimonials`) — **Moved BEFORE pricing**
  10. Pricing Single Plan (`#bh-pricing`)
  11. FAQ Accordion (`#bh-faq`)
  12. Closing CTA (`#bh-closing-cta`)
  13. Coexists with Theme Builder Header (ID 55) & Footer (ID 185)

---

## 2. Copy & Positioning Audit

- [x] **Hero**:
  - Eyebrow: `Personalized Tutoring System`
  - H1: `Add One Chapter, and Blast Builds the Whole Lesson Around It`
  - Subhead: `Upload your notes, record today's class or tell Blast what your teacher covered, and your lessons, practice questions and study sessions are planned around the date of your test.`
  - Body: `Blast Learning is a Personalized Tutoring System for school students and entrance-exam aspirants...`
  - CTAs: `Start My 7-Day Free Trial` and `Get a Guided Walkthrough`
  - Microcopy: `Inaugural price ₹1,699/month for signups before 15 December 2026. GST extra.`
  - Hero Visual: Study Setup App Mockup with 5 input cards ("What do you want to do?").
- [x] **Stats Row**: `500+` studies, `100,000+` students, `IBM · McGraw-Hill` institutional partners, `NEP 2020` curriculum alignment.
- [x] **Four Ways to Start**: `Pick Up Where You Left Off`, `Open Material You Already Created`, `Start With a Study Tip`, `Create New Study Material`.
- [x] **Bring Your Material**: `Blast AI Note Taker`, `Blast Note Taking Form`, `Talk to Blast`, `Upload a File`, `Enter Learning Objectives`.
- [x] **NEP 2020 Cards**: `New Age Learning`, `Holistic Development`, `Innovative Pedagogy`, `Experiential Learning`.
- [x] **Four Learning Principles**: `Competency-Based Learning`, `Critical Thinking`, `Curriculum Load Reduction`, `Holistic Assessment` paired with natural student photography.
- [x] **Science of Learning**: Retrieval Practice & Metacognition with Forgetting Curve graph (`graph.png`).
- [x] **Features Cards**:
  - `Math Genius Maker` (Diagnostic by Design)
  - `Study Guide` (Intuitive by Design)
  - `Study Buddy` (Accountable by Design, human partner chosen by family)
  - `Mind Coach` (Resilient by Design)
- [x] **Testimonials**: All 6 real verified testimonials preserved in full with student/parent locations and course tags.
- [x] **Pricing — Single Plan**: Single card at `₹1,699 / month` (Inaugural price) with 7-day trial terms.
- [x] **FAQ**: 4 approved questions with updated answers for Personalized Tutoring System and 7-day trial.
- [x] **Closing CTA**: `Add Tonight's Chapter and Study From a Finished Lesson`.

---

## 3. Blacklist / Deprecated Strings Audit

- [x] Zero occurrences of `"14-day"` / `"14 day"` / `"Day 14"` / `"two weeks"`
- [x] Zero occurrences of `"No credit card"` / `"no card"` / `"credit card required"`
- [x] Zero occurrences of `"Independent"` / `"Complete"` (as plan names)
- [x] Zero occurrences of `"₹1,299"`
- [x] Zero occurrences of `"Essential"` / `"Advanced"`
- [x] Zero occurrences of `"Tutor Mom"`
- [x] Zero occurrences of `"journey"` / `"transform"`

---

## 4. Technical & Quality Checks

- [x] CSS Scoped under `#blast-homepage` (no leak into `.elementor-55` or `.elementor-185`)
- [x] Zero horizontal overflow verified across 375px, 390px, 430px, 768px, 1024px, 1440px
- [x] Accordion expand/collapse functioning smoothly
- [x] Testimonials carousel navigation functioning smoothly
- [x] Guided Walkthrough modal functioning smoothly
- [x] All images using verified WordPress CDN URLs
