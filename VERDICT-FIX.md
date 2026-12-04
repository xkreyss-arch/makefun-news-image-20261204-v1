# VERDICT-FIX — NI-04 ENTRY v1 FIX ROUND (4 Dec 2026 ~07:32 WIB)

**Bounty:** `news-image-20261204` — "Sum up 4 December's world news in one image",
$100, 50 paid places, no fee. Closes 6 Dec 07:00 WIB. Target TOP-50.
**Repo:** `~/workspace/makefun-news-image-20261204-v1/` (main.py, entry.png,
dossier.json). **NOT submitted. NOT bundled. NOT pushed. NOT committed.**

## What was fixed (all 3 Gemini defects + 1 Muse finding — targeted, no rebuild)

### 1. Pill field truncation — FIXED (defect #1, most important)
- **Was:** `pill_label()` cut field names to 5 letters when they did not fit
  150px at s3 — MIGRA, DISAS, HEALT, POLIT, ECONO, ENERG, COURT — and
  CRIME/CULTURE/TRANSPORT never appeared on the page at all.
- **Measured:** at s3 only 5/16 fields fit the pill budget (label ≤147px so
  the pill clears the number badge); at s2 the longest (TRANSPORT 170.5px)
  still does not fit; **at s1 every field fits** (longest TRANSPORT 97.1px,
  pill left edge 76.9px, badge right edge 25px).
- **Fix:** `pill_label()` now returns the FULL name at s1 (the card body
  size, proven legible at 512px), vertically centred in the 29px pill.
  The name is never truncated.
- **Missing 3 fields:** CRIME/CULTURE/TRANSPORT appear only in ALSO, so
  the first ALSO row carrying each now prints an s1 field tag right after
  the item text — `14 QAEDA AP CRIME` (333.7px), `15 TURIN AP CULTURE`
  (341.1px), `16 MRT AP TRANSPORT` (325.8px), all ≤348px budget.
  Item 16 was shortened `MRT ART` → `MRT` to make the tag fit (the
  TRANSPORT tag clarifies the keyword). CULTURE appears twice (15, 27);
  only the first row is tagged (the second would overflow by 8px).
- **`fields_named_on_page` is now honest:** `render()` tracks every field
  whose full name is actually printed (hero kickers + small-card pills +
  ALSO field tags) and `build_dossier()` counts from that set, not from
  metadata. The assert requires the rendered set to equal all 16 fields.
  Result: **16/16 named in full on the page.**

### 2. Stray "1" tokens in ALSO — FIXED (defect #2)
- **Was:** 9/18 ALSO rows contained a bare `1` (`14 QAEDA 1 AP`, `17 CARIB
  1 AP`, `24 SANCH 1 AP`, `25 HEZB 1 AP`, `26 RIEM 1 AP`, `27 HARRY 1 AP`,
  `28 UTD 1 AP`, `29 KAIST 1 AP`, `30 RUTO 1 AP`) — cryptic, read as a
  parser artifact.
- **Riemann verified live before deciding:** the Riemann hypothesis proof
  IS real (Anthropic mathematician Levent Alpöge + Claude, announced
  20 Nov 2026; Lean/Mathlib communities verified the formal proof
  compiles). The `1` could be read as "1 proof", but as rendered
  (`RIEM 1 AP`) it communicates nothing — so it was removed like the
  other eight. The keyword `RIEM` carries the story.
- **Fix:** all 9 bare `1` tokens removed. Figures that carry real meaning
  are kept: `433` (Vodafone EUR 433M), `5.5` (Turkey quake magnitude),
  `5TH` (Morocco FIFA 5th), `4` (Houthi), `13` (Colombia).
- **Result:** 0 stray `1` tokens (grep-verified).

### 3. Map pin cluster — FIXED (defect #3)
- **Was:** 9/12 pins inside a ~120×70px Europe/Asia box; closest pair
  18.0px — less than the 22px disc diameter, so discs overlapped into
  one red blob at 300px.
- **Fix:** pins repositioned inside their story's geographic region
  (Europe pins spread UK/Germany/Geneva/Kyiv; Russia moved north-west
  near Plesetsk; Nepal/India separated). Minimum centre distance is now
  **24.4px** (pair 2–10 Beijing–Korea); the 9–12 Germany–Geneva pair is
  25.3px. The assert was raised 16px → **22px** (the disc diameter), so
  discs can never overlap again. Closest pair still leaves a ~1px gap
  at 300px, but the white numbers keep the two pins distinct.
- **Result:** pins read as 12 separate markers at 300px and 512px (verified
  visually, enlarged 300px map crop). No red blob.
- **Regions:** the 13 regions are covered by the 31 stories — 9 via pinned
  card stories, 4 via ALSO stories (Caribbean, Middle East, North Africa,
  West Africa). Pins stay inside their correct geographic region.

### 4. Rassvet "30 UP" stale — FIXED (Muse finding, non-fatal)
- **Was:** headline `30 UP` was the October total in orbit (per the
  minister), before the 3 Dec launch.
- **Verified live:** the third Rassvet batch launched 3 Dec 2026 aboard
  Soyuz-2.1b from Plesetsk (Wikipedia/Bureau 1440, Reuters, defence-blog,
  russianspaceweb); Bureau 1440 confirmed all spacecraft in orbit; the
  mission raised the presumed operational total from 30 to 46 (first two
  batches 16 each; third batch count undisclosed, expected 16 → 48).
- **Fix:** headline `30 UP` → **`3RD UP`** (155.0px at s3, fits the 184px
  small-headline budget; `MORE UP` 192.1px and `3RD BATCH` 238.0px do not
  fit). Body ("Russia launches Rassvet satellites.") was already accurate.

## Gates run after the fix (in this session)

### 1. Render + determinism
- `python3 main.py /tmp/ni04_fix_a.png` → 256,080 B,
  sha256 `ebbb1f7d7c526020fb92e3d739b6362d2ec324ad7410ed5834b437bf5bb9b424`.
- Second run `/tmp/ni04_fix_b.png` → **byte-identical** (same sha256).
- PNG 256,080 B < 1 MiB. Dossier from `build_dossier()`: 31 stories,
  16 fields, **fields_named_on_page 16 (from rendered text)**,
  13 regions, 12 pins, no_pin_scene 3. All asserts pass (fields,
  regions, pin distance ≥22px, body wraps to exactly 2 lines, fit checks).
- Repo staged: `entry.png` + `dossier.json` regenerated from the fixed
  main.py (sha256 matches the verified render).

### 2. Visual inspection (Muse-read, NOT GLM)
- **512px:** all 31 stories legible; all 10 small-card pills show FULL
  field names (SPACE, MIGRATION, DISASTER, HEALTH, POLITICS, ECONOMY,
  ENERGY, COURTS, SPORT, TECH); hero kickers name WAR/DIPLOMACY/CLIMATE;
  ALSO field tags CRIME/CULTURE/TRANSPORT legible; 0 stray `1`; pins
  spread (12 separate markers); 0 overlap.
- **300px:** hard constraints HELD — year "2026" correct (zoomed crop),
  "KIM" correct (zoomed crop, not "KIN"), garble 0, DATE CHECK + legend
  readable, pins separate (no red blob), 0 overlap.
- **No reading defects.** The rev5/rev6 footer-overlap defect class is
  still absent (map footer s1, clear of ALSO).

### 3. What was NOT re-run here (Abel's next steps)
- **3-brain re-gate** on the fixed entry (Gemini + DeepSeek retry when the
  Runcrate pool recovers from 529; Muse re-check). The Gemini NO that
  blocked v1 was built on the 3 defects above — all are now fixed and
  measured — but the re-gate must confirm it.
- **Real GLM gate** on the entry (still 529 for vision as of 07:15 WIB).
- **Pre-submit grader gate** — MUST be re-run because main.py changed
  (the 07:17 WIB PASS applied to the v1 main.py only; the fixed main.py
  needs its own fresh-extract / read-only / uid 65534 / different-CWD run).

## Status
- All 3 Gemini defects + the Muse finding are **closed with measurements
  and live verification**. The entry is fixed, rendered deterministically,
  and staged (NOT submitted).
- **Submit decision is Abel's**, after: 3-brain re-gate + real GLM gate +
  pre-submit grader gate on the fixed main.py.
- Bounty closes 6 Dec 07:00 WIB — time remains for the re-gates.

*— Koordinator perbaikan NI-04 v1, 4 Des 2026 ~07:32 WIB.*
