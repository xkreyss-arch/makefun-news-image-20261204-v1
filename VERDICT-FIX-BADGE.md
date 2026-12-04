# VERDICT-FIX-BADGE — Perbaikan badge 2-digit NI-04 v1-fix (4 Des 2026 ~07:40 WIB)

**Koordinator:** fix badge (targeted, bukan rebuild). **Repo:** `~/workspace/makefun-news-image-20261204-v1/`.
**TIDAK submit, TIDAK bundle, TIDAK push, TIDAK commit.**

## Cacat (dari re-gate 3 otak, VERDICT-BRAINS-NI04-V1FIX.md — NO-GO)

`badge()` (main.py:441–444) menulis angka s2 di disc r=11 (diameter 22px).
`_measure("s2","10") = 34,8px` → overhang 6,4px/sisi. Kena nomor 10–13:
8 badge (kartu kecil 10–13 + pin 10–12). Bukti crop re-gate: kartu 10 digit "1"
putih di atas strip scene krem hampir tak terbaca (badge jadi blob merah
rusak); pin 2–10 angka "1" pin 10 tergambar DI ATAS disc merah pin 2,
keduanya menyatu jadi satu massa merah. Akar masalah: assert jarak pin
(≥22px) hanya menghitung diameter disc, bukan lebar label.

## Perbaikan yang dipilih — Opsi A: angka 2-digit ke s1

Satu variabel di `badge()` saja; konten cerita/fakta TIDAK diubah.

```python
size = "s1" if num >= 10 else "s2"
w = _measure(size, str(num))
if w > 2 * r + 0.5:
    raise AssertionError("badge %r at %s is %.1fpx, disc diameter %d" % (
        num, size, w, 2 * r))
img.disc(x, y, r, RED)
img.write(size, str(num), x, y - round(_cap(size) / 2), WHITE, align="c")
```

Alasan: s1 "10" = 20,4px < 22px (muat, margin 0,8px/sisi); s2 "1" = 17,4px
juga muat, jadi 1-digit tetap s2 (legibilitas maksimum). Offset vertikal
disesuaikan per ukuran (`round(_cap/2)`: s2 → 9 seperti semula, s1 → 6)
agar angka tetap terpusat di disc. Assert lebar label kini ada DI DALAM
`badge()` — self-enforcing di semua call site (hero r=12, kartu kecil
r=11, pin r=11) — label tidak akan pernah meluber lagi; assert jarak pin
kini cukup karena label dijamin di dalam disc.

## Pengukuran (diukur independen sebelum perbaikan)

| Label | Ukuran | Lebar | Disc | Hasil |
|---|---|---|---|---|
| "1"–"9" | s2 | 17,4px | 22px (r=11) / 24px (r=12) | muat |
| "10"–"13" | s2 | 34,8px | 22px | **OVERFLOW 6,4px/sisi (sebelum)** |
| "10"–"13" | s1 | 20,4px | 22px | **muat (sesudah)** |
| "1" | s1 | 10,2px | 22px | muat |
| Pasangan pin 2–10 | — | jarak pusat 24,4px | — | disc tidak bersentuhan |

## Gerbang setelah perbaikan

- **Render + determinisme:** 2× jalan, **byte-identik** — PNG 254.494 B,
  sha256 `941ace776f3e65a8c348d7b7c7afbabade6af0bc89b3e6f1c238f1eb10a53ea5`
  (< 1 MiB). Dossier dari `build_dossier()`: 31 cerita, 16 field,
  fields_named_on_page 16 (dari teks render), 13 region, 12 pin.
  Semua assert lolos, termasuk assert lebar label baru di `badge()`.
- **Inspeksi visual crop perbesaran (Muse-read):**
  - Badge kartu 10, 11, 13: "10"/"11"/"13" utuh di dalam disc merah,
    digit putih terbaca penuh, tidak meluber ke strip scene.
    (Kartu 12 tidak di-crop terpisah — ukuran s1 "12" = 20,4px sama
    dengan "10"/"13" yang terverifikasi; assert di `badge()` menjaminnya.)
  - Pasangan pin 2–10: pin 2 ("2" s2) dan pin 10 ("10" s1) dua disc
    merah terpisah dengan celah di antaranya; "10" sepenuhnya di dalam
    disc-nya sendiri, tidak menyentuh disc pin 2. 12 pin terpisah.
  - 512px penuh: masthead, hero, kartu, pill utuh, map, ALSO + tag
    field, DATE CHECK, legenda — semua terbaca, 0 overlap.
  - 300px penuh + crop zoom: "2026" benar (bukan 2025), "KIM" benar
    (bukan "KIN"), garble 0, struktur zona utuh, badge 10 di 300px
    berupa disc merah utuh tanpa luberan.
- **Keempat cacat lama TETAP tertutup (diverifikasi ulang):**
  1. Pill field 16/16 dari teks render (`fields_named_on_page: 16`;
     `pill_label()` nama utuh s1; 0 `[:5]` di main.py).
  2. Token "1" nyasar: 0 baris ALSO mengandung token ` 1 ` (18 baris dicek).
  3. Pin: jarak pusat min 24,4px ≥ assert 22px.
  4. Rassvet: headline `["RUSSIA", "3RD UP"]` (kartu 4).
- **Kebersihan repo:** `__pycache__/` (byproduct pengukuran) dihapus.

## File

- `main.py` (195.843 B, diedit — hanya fungsi `badge()`), `entry.png`
  (254.494 B, sha256 `941ace77…`), `dossier.json` — ketiganya di repo
  dan cocok dengan render terverifikasi.
- `VERDICT-FIX-BADGE.md` (file ini).

## Yang belum / langkah Abel berikutnya

- **Re-gate 3 otak** pada entri hasil perbaikan badge (Gemini retry saat
  503 reda; DeepSeek retry saat pool Runcrate pulih dari 529 — prompt
  tersimpan durable di `ni04_v1fix_deepseek_prompt.txt`).
- **Gerbang GLM asli** pada entri (masih 529 untuk vision).
- **Pre-submit grader gate WAJIB diulang** (main.py berubah lagi;
  PASS 07:33 WIB tidak berlaku untuk versi ini).
