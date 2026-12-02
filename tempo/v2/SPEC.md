# Tempo table v2: lookup spec for the app

Built by `tools/tempo/build_tempo_v2.py`. Data: CC0 (AcousticBrainz 2022-06-23 + MusicBrainz).
v1 (`v1/<abc>.json`, ISRC only) stays live and unchanged, so builds already shipped keep working.

## Files

| Path | Key text | Value |
|---|---|---|
| `v2/isrc/<abc>.json` | uppercased ISRC | `[bpm×10, second peak×10 or 0, danceability×100 or −1]` (same as v1) |
| `v2/song/<abc>.json` | `norm_artist(artist) + "\n" + norm_title(title)` | same row |
| `v2/artist/<abc>.json` | `norm_artist(artist)` | `[median bpm×10, p25×10, p75×10, recordings]` (artists with ≥ 5 recordings) |

- **ISRC files:** `abc` is the first 3 hex digits of SHA-256(ISRC). Entries are keyed by the full ISRC, exactly as in v1.
- **Song and artist files:** `h = lowercase hex SHA-256 of the UTF-8 key text`. The shard is `h[0..<3]`, and the entry key inside it is `h[3..<15]`, 12 hex characters. The files hold no titles or names.

## Lookup order (on a Shazam match)

1. **ISRC** in `v2/isrc`.
2. Otherwise, **title + artist** in `v2/song`.
3. Otherwise, **artist** in `v2/artist`. Use its median only to choose the octave, like the genre range does. Treat it as a weak prior: genre and audio win if they disagree.
4. Otherwise, the genre range plus the tracker, as today.

As in v1, a table tempo only picks half-time or double-time and speeds up the lock. It never moves the beat timing.

**Octave conflicts.** The tempos are machine estimates, and some are off by exactly 2× (spot check, 2 Dec 2026: Blinding Lights is stored as 85.5, really 171; Bohemian Rhapsody as 140, really about 72). If a table tempo, halved or doubled, fits the genre range and the raw value does not, use the genre range's octave. If the tracker's own estimate is confident and agrees with neither, trust the tracker.

**Spot check (2 Dec 2026):** 12 of 15 well-known songs matched by title + artist. 10 were within 1% of the reference tempo and 2 were octave errors. Lose Yourself and Take Five were missing (probably dropped by the agreement filter). Classical music misses, because recordings are credited to performers rather than composers.

## Normalization (must match Python exactly; test with `vectors.json`)

Work on Unicode **scalars**, not `Character`s.

### fold(s)
1. NFKD (`decomposedStringWithCompatibilityMapping`).
2. Drop scalars whose general category is `Mn` (nonspacing mark).
3. Lowercase the result with `lowercased()`.
4. Delete the apostrophes `'` U+2018 U+2019 `` ` `` U+00B4.

### words(s)
1. Replace `&` with ` and `.
2. Every scalar whose general category is not a letter (L\*) or number (N\*) becomes a space.
3. Collapse runs of spaces and trim.

### norm_title(title)
Let `STRIP` be the regex
`\b(feat\.?|ft\.?|featuring|with|remaster(ed)?|radio edit|single version|album version|explicit|clean|mono|stereo|bonus track|from)\b`.

1. `t = fold(title)`.
2. For every `(…)` or `[…]` group (no nesting): if its content matches `STRIP`, replace the whole group with a space. Otherwise replace it with its content padded by spaces.
3. Split on `" - "`. Keep the first part, plus every later part that does not match `STRIP`. Join with `" - "`.
4. Remove `\s(feat\.?|ft\.?|featuring)\s.*$` from `" " + t + " "`, then trim.
5. Return `words(t)`.

Remixes, live and acoustic versions keep their tag, because their tempo can differ: `levels skrillex remix`.

### norm_artist(artist)
1. Split `" " + fold(artist) + " "` with
   `\s+(?:feat\.?|ft\.?|featuring|&|x|and|with|vs\.?|/)\s+|,|;` and keep the first piece.
2. Apply `words`.
3. If the result starts with `"the "`, drop those 4 characters.

So `Calvin Harris feat. Rihanna` becomes `calvin harris`, and `Simon & Garfunkel` becomes `simon` (the MusicBrainz side is cut the same way). `AC/DC` stays `ac dc`.

## Privacy
A request reveals one of 4,096 shards, a bucket of a few hundred songs or artists, to the host. It never reveals the song. No user ID is sent.

## Test
`v2/vectors.json` lists inputs, both normalized forms and the expected SHA-256 for each case. The Swift implementation must reproduce every `artist_norm`, `title_norm` and `key_sha256`.
