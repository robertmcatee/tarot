# Tarot — Design Specification

Live: https://robertmcatee.net/tarot/ · Source: `index.html` (single file) and `STYLE.md` (both read 2027-01-01; live HTML byte-identical to repo `main`).

## The cards: governed by STYLE.md, not by this file

The governing specification for the cards themselves is the **Card Specification in this repo's own `STYLE.md`** ("Card specification (every deck, no exceptions)"). This file does not restate or amend it. Its key figures, quoted from STYLE.md:

- Proportion **7:12** — the standard tarot size (70 × 120 mm); card master **1120 × 1920 px**, generation at 1120 × 1920.
- The frame is full-bleed: outer edge at the card's edge on all four sides, no margin of blank page.
- **One master frame per deck, composited in code over every scene**; border pixel-identical across the deck (verified: max diff 0); scenes are generated inside the frame, cut out of their own repainted frames, and the master frame composited over them — a generator never holds a border.
- The app presents every card at 7:12 — spread, gallery and panel containers all carry the proportion; the image sits flush.
- The cards are wordless (ruled 2027-01-01): no name or number band on the card; the app names each card on screen and in the gallery.
- Ship format per STYLE.md: WebP quality 75 at the full 1120×1920; pre-ship census of 78 files at exactly 1120×1920 per deck, border diff 0, frame span compared across every deck with the same detector.

Deck sections, frame windows, the heritage programme and the art-style list all live in STYLE.md and are amended there.

## Register

Games — its own colours, per the estate ruling that the games carry no ribbon and no Record dress. A single page: hero, deck switcher, spread controls, the reading area, the 78-card gallery, a meaning panel, and a two-line local footer.

## Colours and fonts (values from the code)

- Tokens (`:root`): `--ink:#12101f; --indigo:#1b1740; --indigo2:#262058; --indigo3:#322a6e; --gold:#c9a227; --gold2:#e6c96a; --gold-dim:#9a7d24; --parch:#f3ead3; --parch2:#e9dcbc; --card-ink:#241d33; --muted:#a79fd0; --shadow:5px 5px 0 rgba(0,0,0,.45)`.
- Ground: `--indigo` body with a radial highlight `radial-gradient(1100px 500px at 50% -80px, var(--indigo3), transparent 70%)`. Text `--parch`; secondary text `--muted`; gold is the action/border colour throughout (buttons, card borders, kickers).
- Faces — the page's own, self-hosted: `@font-face` Fraunces (variable 100–900, `fonts/fraunces.woff2`) for all headings, card fallback numerals and panel keywords; `@font-face` Inter (variable 100–900, `fonts/inter.woff2`) for body/UI. Fallbacks Georgia, serif and system-ui, sans-serif. These are local font files for the page's own faces — not copies of any kit block (the kit's face is Tobacco Serif, which this page does not use).

## Load-bearing layout rules (from the code)

- Measure: `.wrap` `max-width:1080px`, centred, padding `0 16px 64px`. Hero centred; `h1` `clamp(54px,11vw,104px)` Fraunces 900 with the star in `--gold`.
- **Deck switcher.** Four buttons in order — Woodbridge, Iona, Winchester, Pasvalys — under a "Deck" label; the active deck's button (`.deckbtn.on`) fills `--gold` with `#1d1a33` text. The choice persists in `localStorage` key `tarot-deck`; the gallery sub-line names the current deck's hand (`#deckHand`, default text "Iona").
- **Spreads.** Controls: Draw one / Three cards / Celtic Cross / New reading (primary, gold-filled). Card slots enforce the Card Specification's proportion in CSS: `.flip` and `.gface` use `padding-top:171.43%` (= 12/7). One-card slot `min(250px,64vw)`; three-card grid max 640px; Celtic Cross is a 3×3 cross grid (430px) plus a four-card staff, stacking at 680px.
- **Cards in the page.** Flip on tap (`.flip` rotateY 180°, .65s); the back is `--indigo2` with a double 45° gold hatch (`rgba(201,162,39,.13)`) and a centred medallion; the front is `--parch` with a 2px `--gold` border and `--shadow`. Reversed cards rotate `.frontIn` 180°. Until art lands, a fallback tile stands in: parchment ground, double gold-dim inner rules, arcana label, big Fraunces numeral/glyph and card name, all sized in `cqw` container units.
- **Gallery.** `repeat(auto-fill,minmax(102px,1fr))`, 12px gap, all 78 cards majors-first; each cell a 7:12 gold-bordered face with the name beneath in `--parch` uppercase; hover lifts the border to `--gold2`.
- **Meaning panel.** Fixed overlay `rgba(10,8,24,.72)`; the panel is a `--parch` sheet, `min(680px,100%)`, 2.5px `--gold` border, bottom-sheet on small screens (radius 14px top only), centred dialog at 700px and up; card face 108×185px at the left, Fraunces keyword line in italic, reversed block split off by a `--parch2` rule.
- Buttons: 2px `--gold` border, transparent ground, `--gold2` text, min-height 48px; hover `rgba(201,162,39,.12)`; active presses 1px down-right.

## Estate kit status

- **No kit, by rule.** The page links neither `estate.css` nor `estate.js` and carries no ribbon and no grouped footer — confirmed in repo code and in the live HTML (zero `estate` references). This matches STANDARDS-QC: the games never carry the ribbon (stripped 2026-12-27) and the grouped footer stands nowhere outside its listed pages. Its `<footer>` is a local two-span line ("Tarot — a game of the house." / meanings note), not the estate footer map.
- No local copy of a shared block exists to flag: no Tobacco Serif `@font-face`, no ribbon markup/CSS, no `.mc` — the name does not appear set on this page.

## Dark mode

None, and none needed as coded: the page is a single dark scheme at all hours (indigo ground, parchment text). There is no `prefers-color-scheme` query and no light variant in the code.

Design changes are made in this file first, then in code. (Card changes are made in STYLE.md first, then in the deck builds.)
