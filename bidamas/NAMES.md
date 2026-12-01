# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Moved names

| bidama | old | new | since |
|---|---|---|---|
| `moji` | `insert_text` | `junjo::insert_ordered` | 0.1.1 |
| `moji` | `sort_strings` | `junjo::sort` | 0.1.1 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `moji` | 文字 | strings — empty, present, longer | 2026-08-02 | KEEP_WITH_NOTE | Strict prefix of live `mojiban` (文字盤) sharing the whole 文字 morpheme. **Note rewritten 2026-08-02 — the prior rationale ("retrievability unharmed since `mojiban` is the longer string") was BACKWARDS: searching the shorter string returns every instance of the longer, which is why the longest name in a chain is self-retrievable and the shortest is not.** Measured: fleet `moji` hits are dominated by **`emoji`** (~3.7–8.5k), an interferer ~30× larger than the `mojiban` the old row cited and never mentioned. Kept anyway, because that mass is **noise, not a misroute** — vendored Unicode tables and font data, unlike `kika`→`kikai` where the interferer was a live pleme-io primitive a reader could believe they had arrived at. `emoji` contains `moji` as a *suffix*, so one leading word boundary excludes the whole family; token-anchored, bare `moji` is ~20 hits. Name-vs-name interference is `mojiban` at ~120 — 5–8× below the 664 that forced the `kika` rename — and blue depends on `katsuji`, on `mojiban` **nowhere**, so the two never meet in a build graph. Rename to `mojiretsu` reached a 2-of-3 majority and was **refuted 3-of-3**: it keeps 文字 whole so it cures nothing, and would make `retsu` (9 importers) a suffix of two live siblings. Do not re-propose. 0 importers. |
