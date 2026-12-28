# Tarot — Style of Record

## Card specification (every deck, no exceptions)

Written 2026-12-27, after three decks shipped at three different frame
widths for want of it. Every deck build conforms to this, and the
pre-ship check measures every deck against it — a deck is never
verified only against itself.

- Card: 1200 × 1500 px (4 wide by 5 tall).
- The frame spans the FULL width of the card — its outer edge at the
  card's edges, no margin of blank page at the sides. (Measured span
  1185–1200 across decks; a frame painted narrow on its page is
  regenerated, never placed small.)
- The frame is centred: top margin equals bottom margin.
- One master frame per deck, composited in code over every scene;
  border pixel-identical across the deck (verified: max diff 0).
- Scenes are generated inside the frame and composed to fit its
  window; a scene that spills and loses an element is repainted,
  never merely cropped.
- Pre-ship: measure the frame span of one card from EVERY deck with
  the same detector and compare the numbers before pushing.: Hiberno-Saxon (Insular)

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

Every card is generated inside the one master frame (frame 2): the frame image is given to the generator, which keeps the border and paints the scene in its window, filling the window completely from edge to edge. Card size, frame, window, and margins are therefore identical across the deck by construction — no cropping, no fitting, no composited borders. Each finished card is trimmed to the frame's outer edge and set at 1200x1500.

## The decks (2026-12-27)

The site carries more than one deck; the reader picks with the Deck switch
and the page remembers the choice. Art lives under `art/<deck>/`.

- **Hiberno-Saxon** — `art/hiberno-saxon/`. The Insular deck above: knotwork
  frame, Kells/Lindisfarne manner.
- **Winchester** — `art/winchester/`. Anglo-Saxon Winchester school,
  c. 1000, the manner of the Benedictional of St Æthelwold: a feathery
  acanthus border in gold, deep blue, crimson and soft green with birds
  among the leaves; scenes of graceful figures with wind-blown fluttering
  drapery, fine ink line and soft colour washes. Construction, settled
  2026-12-27 after the generated borders drifted: scenes are generated
  inside the frame, then each scene is cut out of its own repainted frame
  and the ONE master acanthus frame is laid over it in code — the border
  is the same pixels on all 78 cards (verified: max border diff 0),
  scenes whole, cards 1200x1500. The same rule governs any future deck:
  a generator never holds a border; one master frame, composited.
- **Old Saxon** — `art/old-saxon/`. The earliest Anglo-Saxon manner,
  c. 680, before the Insular flowering: Sutton Hoo metalwork made into a
  frame — gold Style II ribbon beasts with garnet-red cloisonné insets
  and blue-and-white millefiori chequer edging on a deep purple ground,
  garnet bosses at the corners. Scenes stiff and iconic: frontal or
  strict profile, large heads, drapery as patterned panels, flat grounds
  of purple, gold and deep blue in bands. The frame stands at full card
  proportions, 4 wide by 5 tall, its window filling the card like the
  other decks'. (A first frame came out tall and narrow, 9:16; the deck
  built on it was replaced the same day, 2026-12-27, by this wider
  frame and a full regeneration.) Same settled construction: scenes
  generated inside the frame and composed to fit its window — a scene
  that spills and loses an element is repainted, never merely cropped —
  then cut from their own repainted frames, the one master frame
  composited in code, centred with equal top and bottom margins, border
  identical on all 78 (verified: max border diff 0).

Deck order in the switcher is the order of the schools: Old Saxon,
Hiberno-Saxon, Winchester.
