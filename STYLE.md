# Tarot — Style of Record: Hiberno-Saxon (Insular)

Ruled by Robert, 2026-12-27. The deck is painted as Hiberno-Saxon Insular
manuscript illumination — the manner of the Book of Kells and the Lindisfarne
Gospels. (House usage: "Insular," not "Celtic.")

## The idiom
- Flat mineral pigments on vellum: gold, deep ultramarine, red lead,
  orpiment yellow, bright green, bone white, black.
- Every card framed by a knotwork interlace border with beast-head
  terminals and spiral-and-trumpet corner roundels.
- Figures in the manuscript manner: frontal icons or full profile,
  oversized heads, large almond eyes, spiral marks at cheek and joints,
  drapery drawn as flat patterned panels filled with key, step, and
  interlace patterns.
- Grounds are deep blue, patterned carpet, or plain vellum — never a
  realistic landscape with perspective depth; what landscape appears is
  flat, patterned, and symbolic.
- Evangelist-symbol language (winged man, lion, ox, eagle) is native to
  this idiom and belongs wherever the card's iconography calls for beasts.

## Rules
- **No text, letters, numbers, or pseudo-lettering anywhere in the image.**
  (The Fool mock-up's stray pseudo-letter strokes in the sea panel are the
  known fault this rule exists to prevent.)
- Traditional tarot iconography, original compositions. No copying of any
  modern deck's artwork (Rider-Waite included) — the traditional symbols
  are rendered fresh in the Insular hand.
- Subject large, centred, and readable at thumbnail size.
- Approved exemplars (the first four cards): The Fool, The High Priestess,
  Death, The World — generated 2026-12-27 and approved by Robert as
  mock-ups before the full run.

## Production
- Generate portrait (the generator's native output is 1408×1760, 4:5);
  process with `~/workspace/tarot-process.py`: trim to the painting's
  own edge (fraction-based detection), then resize the painting itself
  to exactly 1200×1500 (4:5) so every painting fills its frame
  edge-to-edge — no padding, no bands — palette-quantise to 192 colours,
  save as `art/<slug>.png`.
  Every card's painting must fill the frame — the 2026-12-27 fault was
  padding 4:5 paintings into 2:3 files, which left them floating at
  uneven heights; the deck's shape is 4:5 because the art is.
- Every generated card is read full-size by Muse before it commits.
- Card frames in the app are aspect-ratio 4/5 to match.

## The One Frame

Every card wears the same master frame (frame 2, kept at ~/workspace/tarot-frame/master-frame.png): one Insular knotwork border with beast-head terminals and spiral corner roundels, generated once and composited over all 78 paintings. Each painting is set inside the frame's window (812x1112 at 194,194 on the 1200x1500 card); the paintings' own borders sit under the frame. Card size, frame, window, and margins are identical across the deck by construction.
