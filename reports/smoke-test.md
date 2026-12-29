# Lore Linter Smoke Test Report

- **Generated:** 2026-12-28
- **Mode:** Strictly read-only (`AGENTS.md`). No Notion pages were created or modified.
- **Workspace:** Shreya Daschoudhary's Notion (`2734fc91-8ac9-40df-8ee3-4f613cbc4724`)
- **Scope:** 5 inspected pages (`Samael`, `Tinia`, `Milan`, `Axis`, `Argus `).
  - *Discovery note:* `list-pages (source: "shared")` returned empty, so discovery read the `OC Wiki` hub (`World`, `Magic`, `Characters`), queried the `Characters / Index` schema/rows (3 rows), and searched `"Sam"` to locate the interconnected test pages. Only the 5 pages listed below are audited here.

---

## 1. Source Index

| # | Title | Page ID | URL | Type / Path | Last Edited (UTC) |
|---|---|---|---|---|---|
| 1 | Samael | `4450b2b3-9c4f-808f-a78d-fa90e9c49852` | https://app.notion.com/p/4450b2b39c4f808fa78dfa90e9c49852?pvs=204 | Page (`OC Wiki / Characters / Index`) | `2026-12-29T03:39:11.082Z` |
| 2 | Tinia | `3530b2b3-9c4f-80c9-b60b-d54b00a7aa70` | https://app.notion.com/p/3530b2b39c4f80c9b60bd54b00a7aa70?pvs=204 | Page (`OC Wiki / Characters / Index`) | `2026-12-29T03:37:19.303Z` |
| 3 | Milan | `3550b2b3-9c4f-80bc-aaf4-d3c692930a25` | https://app.notion.com/p/3550b2b39c4f80bcaaf4d3c692930a25?pvs=204 | Page (`OC Wiki / Characters / Index`) | `2026-12-29T03:38:09.544Z` |
| 4 | Axis | `3550b2b3-9c4f-80fc-91e3-eb0491fe8c92` | https://app.notion.com/p/3550b2b39c4f80fc91e3eb0491fe8c92?pvs=204 | Page (`OC Wiki / World / Factions`) | `2026-05-03T01:44:02.812Z` |
| 5 | `Argus ` *(trailing space)* | `36f0b2b3-9c4f-80ca-8632-e1389f5aacae` | https://app.notion.com/p/36f0b2b39c4f80ca8632e1389f5aacae?pvs=204 | Page (`OC Wiki / Magic / Abilities`) | `2026-05-29T23:34:00.233Z` |

---

## 2. Findings

### `[ERROR]` Direct Contradictions

1. **`[ERROR]` Conflicting relationship between `Samael` and `Tinia` (assuming `"Sam"` refers to `Samael`)**
   - **Source A — `Samael` (`4450b2b3-9c4f-808f-a78d-fa90e9c49852`):**
     - Under `# Relationships`:
       > `"Tinia - childhood friend and crush"`
     - Property `Full Name`: `"Samael Cheng"`
   - **Source B — `Tinia` (`3530b2b3-9c4f-80c9-b60b-d54b00a7aa70`):**
     - Under `# Relationships`:
       > `"Sam - her little brother"`
     - Property `Full Name`: `"Tinia Han"`
   - **Conflict:** `Samael` describes Tinia as a `"childhood friend and crush"`, whereas `Tinia` describes `"Sam"` as `"her little brother"`. (Caveat: if `"Sam"` is a different character from `Samael`, see the `[INFO]` item below; workspace search for `"Sam"` returned no separate character page.)

---

### `[WARN]` Missing Properties, Broken Links, Relations, Orphans & Unlinked Mentions

1. **`[WARN]` Placeholder/broken links in `Argus ` (`36f0b2b3-9c4f-80ca-8632-e1389f5aacae`)**
   - Body contains two links pointing to the literal placeholder URL `https://www.notion.so/link` instead of actual Notion pages:
     - `"[Akasha](https://www.notion.so/link)"`
     - `"[Trace](https://www.notion.so/link)"`

2. **`[WARN]` Unlinked ability relation / missing `Known Users` on `Argus ` (`36f0b2b3-9c4f-80ca-8632-e1389f5aacae`)**
   - Body states: `"When Sam uses it, they take the form of butterflies."`
   - `Known Users` relation on `Argus ` is empty, and `Samael` (`4450b2b3-9c4f-808f-a78d-fa90e9c49852`) has no `Abilities` linked.

3. **`[WARN]` Unlinked character mentions in `# Relationships`**
   - `Samael` (`4450b2b3-9c4f-808f-a78d-fa90e9c49852`) mentions `"Tinia"` as plain text rather than linking to `Tinia` (`3530b2b3-9c4f-80c9-b60b-d54b00a7aa70`).
   - `Tinia` (`3530b2b3-9c4f-80c9-b60b-d54b00a7aa70`) mentions `"Sam"` as plain text rather than linking to a character page (e.g., `Samael`, if they are the same person).

4. **`[WARN]` Orphan / empty stub page: `Milan` (`3550b2b3-9c4f-80bc-aaf4-d3c692930a25`)**
   - All properties except `Name` and `Created` are empty (`Full Name`, `Hanzi`, `Kanji`, `Occupation`, `Other Titles`, `Tags`, `Affiliations`, `Abilities`, `Spells`, `Weapons`), and the page body is blank. No inspected page links to `Milan`.

5. **`[WARN]` Missing properties and blank/template bodies across inspected pages**
   - `Axis` (`3550b2b3-9c4f-80fc-91e3-eb0491fe8c92`): `Tags` is empty; page body is completely blank. *(Note: the two-way `Affiliations` ↔ `Members` relation with both `Tinia` and `Samael` is intact.)*
   - `Samael` (`4450b2b3-9c4f-808f-a78d-fa90e9c49852`): `Hanzi`, `Kanji`, `Occupation`, `Other Titles`, `Tags`, `Abilities`, `Spells`, and `Weapons` are empty; sections `Introduction`, `Appearance and Personality`, `Background`, and `Abilities` have no body text.
   - `Tinia` (`3530b2b3-9c4f-80c9-b60b-d54b00a7aa70`): `Kanji`, `Occupation`, `Other Titles`, and `Tags` are empty; sections `Introduction`, `Appearance and Personality`, `Background`, and `Abilities` have no body text.
   - `Argus ` (`36f0b2b3-9c4f-80ca-8632-e1389f5aacae`): `Category`, `Tags`, and `Known Users` are empty.

---

### `[INFO]` Ambiguities to Confirm with the Author

1. **`[INFO]` Is `"Sam"` an alias for `Samael`?**
   - `Samael` (`4450b2b3-9c4f-808f-a78d-fa90e9c49852`) has an empty `Other Titles` field, while `Tinia` refers to `"Sam - her little brother"` and `Argus ` states `"When Sam uses it, they take the form of butterflies."` Workspace search for `"Sam"` did not return a separate character page. Confirm whether `"Sam"` = `Samael` (and whether `Other Titles` should record it).

2. **`[INFO]` Different surnames (`Cheng` vs. `Han`)**
   - `Samael` lists `Full Name`: `"Samael Cheng"` and `Tinia` lists `Full Name`: `"Tinia Han"`. If they are intended to be siblings (per `Tinia`), confirm whether the surname difference is intentional (e.g., half/step-siblings, adoption, maternal vs. paternal names) or part of the same relationship discrepancy flagged under `[ERROR]`.

3. **`[INFO]` Unverified ability prerequisite (`Trace`) — out of smoke-test scope**
   - `Argus ` states: `"Argus requires the caster to have access to [Trace](https://www.notion.so/link) as a prerequisite"`. `Trace` (`3550b2b3-9c4f-804c-814b-eb44eef9c813`, referenced in `Tinia`'s `Abilities` property) was not fetched in order to stay within the 5-page limit. Confirm whether `Sam`/`Samael` also possesses `Trace`.

4. **`[INFO]` Mixed Traditional/Simplified characters in `Tinia`'s `Hanzi`**
   - `Tinia` (`3530b2b3-9c4f-80c9-b60b-d54b00a7aa70`) lists `"Hanzi": "韓天兰"`, combining Traditional `韓` with Simplified `兰` (Traditional: `蘭`; Simplified: `韩`). Confirm whether this mix is intentional.

5. **`[INFO]` Minor formatting / verification metadata**
   - `Argus ` has a trailing space in its title (`"Argus "`).
   - All 5 inspected pages carry `verification.state: "unverified"`.

---

## 3. Summary Counts

| Tag | Count |
|---|---|
| `[ERROR]` | 1 |
| `[WARN]` | 5 |
| `[INFO]` | 5 |
