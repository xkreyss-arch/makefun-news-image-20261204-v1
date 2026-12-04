# VERDICT — NI-04 ENTRY v1 (fresh build, 4 Dec 2026)

**Bounty:** `news-image-20261204` — "Sum up 4 December's world news in one image",
$100, 50 paid places, no fee. Closes 6 Dec 07:00 WIB. Judge GLM-5.3-flash
vision pairwise. Target TOP-50.
**Repo:** `~/workspace/makefun-news-image-20261204-v1/` (kit-init anchor
`e62c61d6501ee22e96ad90c64e8cb35c2f00585d`, round 34513082).
**Entry:** `main.py` (617 lines, fresh from the rev7 SPEC — structure/layout/
font register only; code, comments and organisation written in this session,
never copied byte-identical from the template). Atlas data is the approved
rev7 font data (decompressed sha256 `369eab4f…`).

## Content — fresh day-H research, Friday 4 December 2026

All 31 stories researched from public sources for 4 Dec 2026. Zero
placeholder stories from the rev7 template slate are reused.

- **Hero 1 — KYIV MOURNS / 13 DEAD** (WAR, EASTERN EUROPE, BBC, OFFICIAL):
  Russia struck Kyiv a 3rd straight day (3 Dec); drone hit the Oasis
  shopping centre roof in Obolon; 13 killed in Kyiv over 2–3 Dec;
  Mayor Klitschko declared Friday 4 Dec a day of mourning.
- **Hero 2 — KIM RETURNS / HOME AT DAWN** (DIPLOMACY, EAST ASIA, AP,
  REPORTED): Kim Jong Un returned home at dawn Friday 4 Dec (Reuters)
  after his first state visit to China (1–3 Dec, Beijing + Tianjin);
  first state visit by a North Korean leader to China in 44 years.
- **Hero 3 — EL NINO / RECORD** (CLIMATE, GLOBAL, UN, OFFICIAL): WMO
  3 Dec — strongest El Niño on record (since 1950), set to peak Dec–Jan;
  sea temps +3.7°C Dec, +3.8°C Jan; near-100% persists through Mar 2027.
- **Small 4–13:** Rassvet launch (SPACE), UK asylum £1bn (MIGRATION),
  Nepal 5,366 flood dead (DISASTER), UN $2.8bn Horn of Africa (HEALTH),
  India women's quota bills (POLITICS), German EV boom (ECONOMY),
  Korea EV plan (ENERGY), Chile fines runners (COURTS), Gukesh draws
  7th (SPORT), Huang grilled by Senate (TECH).
- **ALSO 14–31:** Qaeda arrest, Torino 120y, Taichung MRT art, Caribbean
  El Niño warning, Houthi attack, Morocco FIFA 5th, Vodafone €433M,
  UAE quits Sudan Quad, Sudan, Turkey 5.5 quake, Sánchez probe,
  Hezbollah protest, Riemann proof, Harry/Meghan, Man Utd, KAIST AI,
  Ruto teachers, Colombia visit.
- **DATE CHECK (12, none in the 31):** BUFFETT 1 DEC, CAINE 1 DEC,
  OPEC 30 NOV, MARS 26 NOV, GOLD 2 DEC, VIRUS 1 DEC, STORM 30 NOV,
  GAS 29 NOV, WHEAT 28 NOV, COMET 27 NOV, TIGER 26 NOV, BALLET 1 DEC.
  ("QUAKE 28 NOV" deliberately dropped — Turkey quake is in the slate;
  "OPERA" deliberately not used — Kyiv Opera is part of the Kyiv story.)
- **Strip:** `31 STORIES | 16 FIELDS | 13 REGIONS | 13 DEAD | 5366 LOST | 2026`.

## Gates run in this session

### 1. Measurement (before writing main.py)
Slate measured against the rev7 atlas (`/tmp/ni04_measure2.py`).
v1 slate: 29 FAILs (hero headlines too long at s4, small headlines too
long at s3, ALSO items too long at s3 — s4/s3 advances are wider than
estimated). v2 slate (shortened headlines, abbreviated ALSO keywords):
**0 FAILs** after fixing 2 ALSO items (`15 TURIN AP`, `19 FIFA 5TH AP`).
All 31 stories, DATE CHECK, legend, footer fit within their pixel budgets.

### 2. Render + determinism
- `python3 main.py /tmp/ni04_a.png` → 258,133 B,
  sha256 `0fe90af7a606b73cdf703c81cecb4b7787aabfc1795a3548814324d2baf9d0f4`.
- Second run `/tmp/ni04_b.png` → **byte-identical** (same sha256).
- PNG 258,133 B < 1 MiB. Dossier from `build_dossier()`: 31 stories,
  16 fields, 13 regions, 12 pins, no_pin_scene 3, date
  "FRIDAY 4 DECEMBER 2026". All asserts pass (fields, regions, pin
  distance ≥16px, body wraps to exactly 2 lines, fit checks).

### 3. Visual inspection (Muse-read, NOT GLM)
- **512px:** all 31 stories legible; heroes, small cards, ALSO list,
  DATE CHECK, legend, map footer all readable; 0 overlap. Field pills
  clear the number badges (min pill left edge 27.7px > badge right 25px).
- **300px:** hard constraints HELD — year "2026" correct (zoomed crop
  verified), "KIM" correct (zoomed crop verified, not "KIN"), garble 0,
  DATE CHECK header readable, legend present, 0 overlap. Hero + small
  headlines + ALSO items stay readable; body text is texture (as in rev7).
- **No reading defects.** The rev5/rev6 footer-overlap defect class is
  absent (map footer is s1, ~200px, clear of ALSO).

### 4. Blind-pick vs top 3 NI-03 — MUSE-SIMULATED (bukan GLM), non-blind
**GLM gate could NOT run:** Runcrate pool returns HTTP 529
`overloaded_error` on ALL vision calls (3 opponents × 3 retries,
`blind_viper_ni04.py`, run 07:15 WIB — 0 valid trials, no JSONL).
A text probe succeeded twice just before (GLM-5.3-Flash answered "OK",
cost 0, ~2.4 s), so the pool is NOT recovered for vision workloads.
The real GLM gate on the ENTRY (not just the template) is still
REQUIRED before any submit. The rev7-gate coordinator's patient runner
(43e2644d) is still retrying the pool.

Fallback: Muse-simulated blind-pick, 6 comparisons (1 per opponent ×
size — a deterministic judge repeats, so 1 trial per (opponent, size)
is the informative unit; the 16-trial protocol is for the stochastic
GLM judge). Judge prompt verbatim from `blind_viper_template.py`
(5 criteria, JCP-1..JCP-14). Positions flipped per pair.

| Pair | Ours pos | Verdict | Margin | Decisive reason |
|---|---|---|---|---|
| jakadul @512 | B | JAKADUL | 1 | Depth: jakadul 3–4 body lines vs ours 2 lines + WHY. Same gap as rev7. |
| jakadul @300 | A | OURS | 2 | Ours fully readable (31 headlines); jakadul dense text → texture. |
| lavenderhawk @512 | A | LAVENDERHAWK | 1 | Depth + hero images (3–4 body lines, drawn scenes) vs ours 2 lines. |
| lavenderhawk @300 | B | OURS | 2 | Ours 31 readable headlines; lavenderhawk grid → texture (hero + numbers only). |
| swaylows @512 | A | OURS | 1 | Breadth 31=31, DATE CHECK ~12, WHY on all cards, hero selection (Kim return #2 > India bill #2) outweigh swaylows' body-length + scene. Thinner than rev7's 2 (our hero 3 El Niño ties swaylows' El Niño; rev7's November 2°C beat it). |
| swaylows @300 | B | OURS | 2 | Ours 31 readable headlines; swaylows hero + numbers only. |

**Pooled: 4–2, OURS WINS. 300px 3–0 (margins 2/2/2, total 6).
512px 1–2 (jakadul −1, lavenderhawk −1, swaylows +1). Net margin +5.**
Split (JCP-7): 300px dominance holds; 512px still 1–2.

### 5. Comparison to rev7 (template base)
- Pooled **identical 4–2** (rev5/rev6/rev7/rev8 all 4–2). Net margin
  +5 vs rev7's +6 (swaylows @512 margin 1 vs 2).
- The 512px depth gap (body 3–4 lines + richer scenes) is STILL the
  only losing axis — unchanged across rev5→rev8→this entry. The
  architecture ceiling (pooled 4–2 within the 1024px budget) is
  confirmed a 5th time. Closing it needs body 3–4 lines + bigger
  scenes, which needs vertical space that does not exist without
  cutting cards (rev8 proved cutting cards loses breadth and narrows
  the margin). **No further structural iteration is expected to help.**
- What this entry adds over rev7: fresh 4 Dec content (the actual
  contest day), 0 placeholder stories, verified day-H facts.

## JANGAN ULANGI — compliance
- Pixel font: NOT used (TTF atlas, s1–s5). Hero pill overlap: none
  (src+pil asserted ≤312px). DATE CHECK: no hero/ALSO name (KIM, QUAKE,
  OPERA all excluded). Fields: 16, all named on page (not only via
  ALSO). Story count 31 (≥16). Year "2026" correct at 300px. "KIM"
  correct (not "KIN"). Body: complete sentences, not fragments.
  Breadth 31 (not cut). TIMELINE: not brought back. Footer: s1, no
  ALSO collision. Atlas auto-approval (Naufal 05:36 WIB) used only for
  the approved atlas content.

## Staging
- `main.py` in repo, renders deterministically, dossier from
  `build_dossier()`. `entry.png` (258,133 B, sha256 `0fe90af7…`) +
  `dossier.json` staged in repo.
- **NOT submitted. NOT bundled.** Submit decision is Abel's.
- **Blocker before submit:** the real GLM gate on the ENTRY must run
  (pool 529 for vision as of 07:15 WIB). If the pool is still 529 at
  submit time, the decision is Abel's (Muse-simulated verdict only).
- **Pre-submit grader gate still to run** (fresh extract, read-only,
  uid 65534, different CWD, grader argv, root-owned 0777 out dir).
- Bounty closes 6 Dec 07:00 WIB; submissionCount was 0 at 07:00 WIB
  4 Dec. No rush — entry is staged, gate first.
