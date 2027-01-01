# Tarot — Style of Record

## Card specification (every deck, no exceptions)

The definitive spec, adopted 2026-12-27 at Robert's ruling after three
decks shipped at 4:5 in three different frame widths. Every deck build
conforms to this, and the pre-ship check measures every deck against
it — a deck is never verified only against itself.

- Proportion 7:12 — the standard tarot size (70 × 120 mm). Card
  master 1120 × 1920 px; generation at 1120 × 1920.
- The frame is full-bleed: its outer edge at the card's edge on all
  four sides, no margin of blank page anywhere. A frame painted
  narrow on its page is regenerated, never placed small.
- One master frame per deck, composited in code over every scene;
  border pixel-identical across the deck (verified: max diff 0).
  The window of each deck's master frame is measured and recorded
  in that deck's section below before scenes are generated.
- Scenes are generated inside the frame and composed to fit its
  window; a scene that spills and loses an element is repainted,
  never merely cropped.
- The app presents every card at 7:12 — spread, gallery and panel
  containers all carry the proportion; the image sits flush.
- The cards are wordless (ruled 2027-01-01): no name or number band
  on the card — the picture stands alone, as in the Visconti–Sforza
  originals. The app names each card on screen and in the gallery.
- Pre-ship: census of 78 files at exactly 1120 × 1920; border diff
  0; the frame span of one card from EVERY deck measured with the
  same detector and compared; full-size cards read before pushing.

## First deck: Iona (Insular manner)

Ruled by Robert, 2026-12-27. The deck is painted as Insular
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

- **Iona** — `art/iona/`. The Insular deck above: knotwork
  frame, Kells/Lindisfarne manner.
- **Winchester** — `art/winchester/`. Anglo-Saxon Winchester school,
  c. 1000, the manner of the Benedictional of St Æthelwold: a feathery
  acanthus border in gold, deep blue, crimson and soft green with birds
  among the leaves; scenes of graceful figures with wind-blown fluttering
  drapery, fine ink line and soft colour washes. Master frame window:
  (256, 250)–(865, 1682) of 1120×1920.
- **Woodbridge** — `art/woodbridge/`. The earliest Anglo-Saxon manner,
  c. 680, before the Insular flowering: Sutton Hoo metalwork made into a
  frame — gold Style II ribbon beasts with garnet-red cloisonné insets
  and blue-and-white millefiori chequer edging on a deep purple ground,
  garnet bosses at the corners. Scenes stiff and iconic: frontal or
  strict profile, large heads, drapery as patterned panels, flat grounds
  of purple, gold and deep blue in bands. Master frame window:
  (262, 262)–(864, 1665) of 1120×1920.

All three decks were rebuilt on 2026-12-27 to the Card Specification
above (7:12, 1120×1920, full-bleed frames), replacing the first 4:5
builds. Insular master frame window: (239, 266)–(880, 1654).
Construction for every deck: scenes generated inside the frame and
composed to fit its window — a scene that spills and loses an element
is repainted, never merely cropped — then cut from their own repainted
frames, the one master frame composited in code; a generator never
holds a border. Border identical on all 78 of each deck (verified:
max border diff 0); census 78 × (1120×1920) per deck.
Ship format: WebP quality 75 at the full 1120×1920 (ruled
2026-12-27 after the PNG build reached 4.1 MB per card — WebP q75
averages ~0.6 MB with no visible loss at screen size; PNG masters
are a build intermediate only, never shipped).

Deck names ruled by Robert, 2026-12-27: the decks are named for
places — Woodbridge, Iona, Winchester, Pasvalys. The manner names
(Anglo-Saxon, Insular, Winchester school, Karpiniai) name the
styles, not the decks. Deck order in the switcher is the order of
the schools: Woodbridge, Iona, Winchester, Pasvalys.

## The deck programme — family heritages first (settled 2026-12-27)

The decks to build, in order, cover the family's heritages before any
other manner is taken up: Aztec (Mexican, c. 1500, underway);
Jacobean (English, c. 1603–25, crewelwork); Fraktur (German);
Mozarabic (Spanish, the Beatus manuscripts); Lithuanian (karpiniai
cut-paper); Habana (Cuban, cigar lithography); American (album-quilt
appliqué). Already built: Woodbridge (Anglo-Saxon, English, c. 680), Iona (Insular
(Irish, c. 800), Winchester (English, c. 1000). Scottish is not a
family heritage — McAtee is an Irish name, Mac an tSaoi of Oriel; the
tartan is a modern registered sett, a taste, not a lineage — and no
Scottish deck is in the programme. Carolingian, Romanesque, Gothic,
Marseille and Talavera wait until the heritage set is complete.

## Art-style decks — a second list, taken up over time (2026-12-31)

Alongside the heritage programme, Robert keeps a list of decks in
named artistic styles, to be built one at a time, not all at once:
the Visconti–Sforza revival (Milan, c. 1450; samples of record in
`~/workspace/tarot712/visconti/`) and an Art Nouveau deck in the
manner of Alphonse Mucha (added 2026-12-31 from the Mucha Foundation
page Robert sent). Neither displaces the heritage order; each waits
for its own go-ahead.

## Fourth deck: Pasvalys (Karpiniai manner; built 2026-12-27)

Lithuanian karpiniai paper cutting: symmetrical white cut-paper lace
— a Tree of Life of curling stems, tulips, birds and stars with
geometric sash-pattern bands — on a deep indigo-black ground; scenes
cut in layered silhouettes, white work over soft red and pale gold
underlayers, in Lithuanian folk dress with wooden farmhouses, carved
crosses and pines. Death is Giltinė with her scythe among the carved
crosses. Robert named the deck for the art itself (2026-12-27).
Window (fractions of the card): left 0.22054, top 0.20104, right
0.78125, bottom 0.80052. Art lives in art/pasvalys/. In the switcher
it stands after Winchester.


## Aztec manner — Sveshnikov, from the deck itself (ruled 2026-12-27)

The Aztec deck is painted in the manner of V. M. Sveshnikov's
"Maya" playing cards (Colour Printing Plant, St Petersburg, 1975),
applied to the Aztec empire: flat lithographed colour bounded by
hard black contours, no shading or modelling, a limited palette of
red, deep blue, gold-ochre, black and a little green on a warm
cream ground, figures in strict profile with dense flat pattern on
every garment — the deck is codex-drawn, and so is this one. The
manner is anchored on the actual cards: a staged reference of the
1975 courts sits at ~/workspace/sveshnikov-courts.jpg and is passed
to the generator on every Aztec generation. A first attempt made
from a written description alone came out as glossy modern fantasy
and was rejected by Robert; the Codex Borgia frame and samples and
the description-built Sveshnikov frame before it are all
superseded. Master frame of record: leopard bands, stepped frets,
feather plumes and sun-face medallions in the flat manner. Window
(fractions of the card): left 0.17054, top 0.10781, right 0.82946,
bottom 0.8901. The translation rule stands: every scene in Mexica
terms, nothing European. Sample of record: The Fool — a merchant's
son in profile on the causeway, Tenochtitlan across the lake.
