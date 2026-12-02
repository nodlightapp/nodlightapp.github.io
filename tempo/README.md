# Nodlight tempo table

Song tempo data used by Nodlight to dance at the right speed, as static JSON shards.

- **`v1/`**: keyed by ISRC, about 1.8 million songs. `v1/<abc>.json`, where `abc` is the first 3 hex digits of SHA-256(uppercase ISRC). Each entry is `"ISRC": [bpm × 10, second tempo peak × 10 (0 if none), danceability × 100 (-1 if none)]`.
- **`v2/`** (when present): the v1 ISRC data, plus lookups by normalized title + artist and by artist. Keys are SHA-256 hashes, so the files contain no titles or names. See `v2/SPEC.md`.

Clients request a whole shard (hundreds of entries), so the host never learns which song was looked up.

## Sources (both public domain, CC0 1.0)

- [AcousticBrainz](https://acousticbrainz.org/) low-level rhythm features, data dump of 2022-06-23. AcousticBrainz stopped collecting data in 2022, so nothing here is newer. Tempos are machine estimates: the median of all submissions for a recording.
- [MusicBrainz](https://musicbrainz.org/) database export (core data): recordings, ISRCs and artist credits.

This table is also released under CC0 1.0 (see LICENSE). Thanks to the MetaBrainz Foundation and the AcousticBrainz and MusicBrainz communities.
