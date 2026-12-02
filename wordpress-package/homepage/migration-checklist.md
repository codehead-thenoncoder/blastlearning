# Migration & QA Checklist — Blast Learning Homepage Redesign

## 1. Structural & Content Alignment (`https://blastlearning.in`)

- [x] **Section Flow Verified (`homepage-elementor.html` & `index.html`)**:
  1. Hero (`#bh-hero`) — Dark navy anchor with `hero_personalized_tutoring.jpg`
  2. Proof Stats Band (`#bh-stats`) — 4 verified proof metrics on white surface
  3. NEP 2020 (`#bh-nep`) — 4 pillars with flat SVG vector icons (zero cartoon clipart/emojis)
  4. Four Learning Principles (`#bh-principles`) — Alternating 2-column visual showcase with custom 3D studio illustrations (`principle_competency.jpg`, `principle_critical_thinking.jpg`, `principle_curriculum_load.jpg`, `principle_holistic_assessment.jpg`)
  5. Science of Learning (`#bh-science`) — Uniform 2×2 animated dark-stage cards with live vector motion (`Spaced Repetition & Retrieval`, `Metacognition`, `The Forgetting Curve`, `Prerequisite Dependency Mapping`)
  6. Features (`#bh-features`) — `GAP Assessment`, `Study Guide`, `Mind Coach` (`Study Buddy` temporarily hidden)
  7. Observed Evidence / Testimonials (`#bh-testimonials`) — 6 real student/parent reviews on light canvas
  8. Pricing (`#bh-pricing`) — Single-plan `All-Access Membership: Complete AI Tutor & Mastery Platform` (₹1,699/month after 7-day free trial) matching `https://blastlearning.in/courses-personalized-ai-tutor/`
  9. FAQ Accordion (`#bh-faq`) — 3 clean full-width expanding rows (`Study Buddy` FAQ temporarily hidden)
  10. Closing CTA (`#bh-closing-cta`) — Dark navy anchor matching live closing callout
  11. Coexists cleanly between WordPress Theme Builder Global Header (ID 55) & Footer (ID 185)

## 2. Design & Visual Craft Checks

- [x] **60-30-10 Color System**: 60% Warm Ivory (`#FAF8F5`) & White (`#FFFFFF`), 30% Structural Royal Berry (`#A8005A`) & Deep Slate (`#0F172A`), 10% Logo Magenta (`#ED1E79`), Cerulean (`#008CD3`), Cyan (`#00DFD8`) accents.
- [x] **Hover-Only Rotating Radial Underglow**: Strictly zero chromatic glow at rest; rotating conic aura renders strictly behind the opaque `#FFFFFF` card face (`::before` at `z-index: 1`, `::after` at `z-index: 0`) on `:hover`.
- [x] **Zero Emojis / Clipart Stickers**: Replaced legacy PNG thumbnails with animated inline flat SVGs.
- [x] **Navbar & Footer Parity**: `index.html` uses the exact live Header 55 (`Home`, `Courses` dropdown with `Math Genius Maker` + `Study Guide`, `FAQs`, `About Us`, `Contact`, `Sign Up Now`, `Login`) and exact live Footer 185 (6 columns, full-color logo, social icons, centered copyright).
- [x] **CSS Isolation**: All homepage body styles strictly scoped under `#blast-homepage`; modal dialog triple-locked hidden until opened.
