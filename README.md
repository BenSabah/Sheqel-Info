# SHEQEL — The Online Catalog of Israel Numismatics (1927 – Present)

Archived and modernized static HTML/CSS edition of **SHEQEL**, compiled by Pinchas Bar-Zeev — an English-language reference catalog covering Israeli coins, banknotes, medals, tokens, and related numismatic articles.

**Live site:** <https://www.bensabah.com/Sheqel-Info/>

## Project Structure

```text
Sheqel-Info/
├── index.html          # Entry page
├── 1-1.html … 9-4.html # Catalog pages (46 HTML/HTM files total)
├── styles.css          # Shared modular stylesheet (102 rules, ~4.8 KB)
├── images/             # Catalog item photography (2,028 JPEGs)
├── site_images/        # Shared UI assets (logo, background, favicon)
├── articles/           # Reference articles (35 PDFs)
```

## Modernization & Optimization Highlights

This repository is a cleaned-up, lightweight static preservation of the original catalog:

- **Modular CSS ([styles.css](styles.css)):** Migrated all inline styles, embedded `<style>` blocks, legacy `<font>` tags, and deprecated HTML presentational attributes into a single composable stylesheet (**102 rules**, **~4.8 KB raw / ~1.5 KB gzipped**).
- **Color & Class Normalization:** Unified near-identical RGB colors (within ±5 per channel) to their dominant values and replaced per-page classes with reusable semantic/utility classes.
- **Clean HTML:** Promoted universal defaults (`body` font, `p` vertical margin, `td` border/padding) to base CSS; removed dead FrontPage/IE attributes (`height="1%"`, `dir="ltr"`, `lang="en-us"`, unused table IDs); stripped empty and redundant nested `<span>` tags.
- **Performance:** Added `loading="lazy"` to all **2,140** below-the-fold catalog images (keeping the 46 header logos eager).
- **Lossless Asset Compression:**
  - Stripped non-rendering JPEG metadata (`APP1`/`APP12`/`APP13`/`COM`) and ran `jpegtran` Huffman + progressive optimization (**59.19 MB → 55.77 MB**, pixel-for-pixel SHA-256 verified with `djpeg`).
  - Recompressed all 35 PDFs with `qpdf` (`--object-streams=generate --recompress-flate --compression-level=9 --decode-level=generalized --remove-unreferenced-resources=yes`) (**7.35 MB → 6.93 MB**, zero warnings/errors).
- **Broken Link Fixes:** Restored missing/URL-encoded image references so all 2,069 assets in `images/`, `site_images/`, and `articles/` are actively referenced.

## Local Viewing

No build step or server is required — open [`index.html`](index.html) directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

## Credits

Original catalog content compiled and authored by **Pinchas Bar-Zeev**.
