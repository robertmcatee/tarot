# Tarot

A tarot game of the house, at [robertmcatee.net/tarot](https://robertmcatee.net/tarot/).
One static `index.html` — no build step, no external requests; the type (Fraunces and Inter) is self-hosted in `fonts/`.

## Play

- **Draw one** — the card of the day.
- **Three cards** — Past · Present · Future.
- **Celtic Cross** — ten positions: Present, Challenge (laid across the Present), Foundation,
  Recent Past, Crown, Near Future, Self, Environment, Hopes & Fears, Outcome.
- **New reading** — reshuffles the current spread.

Shuffle deals face-down. Tap a card to turn it over; about 30% of cards land reversed
(the face is rendered upside down). Tap a face-up card to open its meaning: name, position,
orientation, keywords, and a sentence of interpretation. The deck gallery at the foot shows
all seventy-eight cards; tapping any of them opens the same panel, with the reversed reading
shown beneath for reference.

## The deck

The full 78: twenty-two Major Arcana (The Fool 0 – The World 21) and fifty-six Minor Arcana
(Wands, Cups, Swords, Pentacles; Ace–10, Page, Knight, Queen, King). Card names and
associations are the traditional ones; every keyword set and meaning sentence was written
for this deck in its own words — nothing is copied from a published guidebook.

## Art

Card faces load `art/<slug>.png` (portrait, 2:3 — the app's frames match, so art is never cropped) when present and fall back to a designed
placeholder tile — roman numeral for the majors, suit sign for the minors — so the game is
fully playable with no art at all, and art can land card by card with no code changes.
Slugs: majors like `the-fool`, `the-high-priestess`, `judgement`; minors like
`ace-of-wands` … `king-of-pentacles`. See `STYLE.md` for the art direction.
