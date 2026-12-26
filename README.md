# Serial 06 — Brutalist Swiss Poster (REDESIGN)

**NEW concept:** A raw brutalist Swiss-poster portfolio for creative developer **Rafiul Islam (Demo)**, Khulna. This redesign replaces the previous same-template version of serial 06 with a completely different anti-decoration poster system. All people, projects, numbers and contact details are fictional and clearly labelled DEMO.

## Platform / vibe
- Single self-contained `index.html` — no external assets, fonts, images or libraries. CSS + vanilla JS + canvas only.
- White / black / red only (`#fff`, `#0a0a0a`, `#e10600`). Helvetica/Arial bold uppercase, huge poster type with outlined display word.
- Strict visible grid: 3px black borders everywhere, ruled sections, numbered index heads, stark oversized numbers.
- **No rounded corners anywhere** (`border-radius:0 !important` globally). No gradients, no soft shadows, no decoration.

## Real animated 3D scene
- Custom canvas 3D projection engine (no CDN, no images): five **rotating brutalist blocks** (black, red, concrete-white) — cubes and slabs tumbling on independent axes with perspective depth.
- **Flat-shaded faces with quantised 4-step stark lighting** — deliberately no gloss, no gradient, no soft shadow; instead a single hard offset black shadow pass behind every block, plus hard black edges on every face. The anti-Blender-gloss contrast is the point.
- High-resolution rendering: canvas sized to its stage with **devicePixelRatio capped at 2**; animation pauses off-screen via IntersectionObserver; `prefers-reduced-motion` renders one static frame and stops the marquee.
- The stage fills the full content width on desktop and phone (clamp height 340–560px) over a ruled grid background, with an outlined oversized "06" — no clipping, no tiny canvas, no empty gap.

## Modules
1. DEMO bar + top index bar (name / Khulna / est. / live Asia/Dhaka clock) + numbered index nav.
2. Poster hero: giant RAFIUL ISLAM. type, role row with red availability block.
3. 3D brutalist blocks stage (above), labelled FIG. 01.
4. Red marquee strip (CSS animation, reduced-motion safe).
5. Manifesto — three numbered statements, one inverted black.
6. **Project index table** — number / title / type / year rows that invert black on hover, focus and tap; selecting a row loads its detail into the red panel below.
7. Capabilities A–D grid with ruled service lists.
8. Oversized stats row (demo numbers).
9. "How I work" numbered rules.
10. Black contact block with giant LET'S BUILD. type, WhatsApp placeholder + email CTAs, footer index, demo disclaimer, sticky mobile CTA.

## Interaction
- Tap/click/Enter on any project row → row inverts (red number cell) and the red detail panel updates with description, role, stack and result (`aria-live`, `aria-pressed`).
- Live Khulna clock in the top bar; auto year in hero/footer.
- WhatsApp CTA is a placeholder: `https://wa.me/8801000000000` — replace with the real number.

## Phone rules
- Viewport meta with `viewport-fit=cover`; no horizontal overflow/clipping at 360–390px (clamp poster type, index table collapses to number/title/year, wrapping meta rows).
- 16px+ body text, 48px+ tap targets (nav 52px, project rows 64px+, CTAs 60px).
- Sticky mobile CTA (Index of Work + WhatsApp) with safe-area padding; hidden on desktop.
- `prefers-reduced-motion`: marquee and 3D animation stopped (static 3D frame), smooth scroll off.
- Desktop: full 4-column index table with type column, 2-column capabilities, 4-column stats/footer, wider poster type.

## Replace-demo checklist
- [ ] Real name, city, availability and start year.
- [ ] Real projects in the index (title/type/year/description/result) — edit the `PROJECTS` array in the script.
- [ ] Real stats (projects, years, clients) or remove the row.
- [ ] Real WhatsApp number (search `8801000000000`) and email (`hello@example.com`).
- [ ] Manifesto/rules wording in the owner's own voice.
- [ ] Remove DEMO bar/disclaimer only after all sample data is replaced.

## Signature wow moment (masterpiece pass)
Scroll velocity tumbles the whole brutalist block stage (rotate/skew/translate with physics decay). Hover/tap/focus any index row: hard glitch-invert with red/black channel split. Square block cursor trail + stepped hard-shadow buttons on desktop; reduced-motion disables tumble/glitch/trail.
