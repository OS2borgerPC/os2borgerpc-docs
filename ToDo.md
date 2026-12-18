# Highest priority

> os2borgerpc installationsguide: "Lav Bootable USB på Ubuntu Linux" is missing step 3.

`os2borgerpc-installationsguide.md` line 48: `3. XX mangler noget XX`.

> missing link

`drift/opgradering.md` line 33: `[Læs mere om backup her.]()` is a link with no target.

---
## Medium priority

> Images referenced by URL instead of local files in `assets/images/` (15 in total)

- `drift/release-notes.md` (7)
- `os2borgerpc-installationsguide.md` (4)
- `udvikling/arkitekturdiagram.md` (2)
- `udvikling/byggeprocess.md` (1)
- `udvikling/contribution-guidelines.md` (1)

---
## Lowest priority


>Some links lead directly to the documentation site `os2borgerpc.os2.eu/` instead of the redirection site used across most others `os2borgerpc.github.io/`

`bruger/administrationssiden/overvaagning.md`, line 44
`bruger/administrationssiden/overvaagning.md`, line 53

---
## Notes

All images in `bruger/administrationssiden` are now local. The remaining URL-referenced images are listed under Medium priority.

---
## Other

### Summary of changes (branch `update-docs`, uncommitted)

All changes are in `docs/bruger/administrationssiden/` plus `assets/images/`, apart from `Gemfile.lock`.

- **New page:** `2FA_paa_computere.md` filled out (three setup steps, authenticator app table, screenshot). `brugergraensefladen.md` now links to it instead of the "DOKUMENTATION SKAL OPRÆTTES" placeholder.
- **Images:** 13 local images added in `assets/images/`. GitHub user-attachment URLs replaced with local paths, and all `XX indsæt billede` placeholders replaced with images (`sites`, `computers`, `configurations`, `scripts`, `taend_sluk`, `2fa`). The Hændelser placeholder in `overvaagning.md` was removed without a replacement image.
- **Placeholders and links:**
  - Other `XX…XX` / `X…X` markers are replaced with real text or links (`overvaagning.md`, `scripts.md`, `taend_sluk_tidsplan.md`).
  - Old `/docs/manual/...` and `/docs/administrationssiden/...` link paths are corrected to `/docs/bruger/administrationssiden/...`.
  - Cross-links are added between pages.
- **Content additions:**
  - `brugergraensefladen.md`: descriptions for Site-indstillinger, 2FA, Brugere, Images and Dokumentation.
  - `scripts.md`: input parameters section expanded.
  - `grupper.md`: notes on script association and re-running.
  - `computere.md`: a note on group membership and configuration.
  - `konfigurationer.md`: a note on values without a leading `_`.
  - `taend_sluk_tidsplan.md`: an exceptions/overlap description.
- **`overvaagning.md`:** heading levels shifted by one, a "Sikkerhedsscripts" intro extended, and the Hardware_cabinet link added. The list of steps was renumbered, and the "UNDER UDARBEJDELSE" section was removed.
- **Formatting:** Jekyll `{: .note }` blocks replaced with plain blockquotes or bold text in `sites.md`, `scripts.md` and `taend_sluk_tidsplan.md`.
- **Typos and grammar:** many fixed (for example "ventremenuen", "godtt", "re valgmuligheder", "modicere", "Inputparamtre").
- **Removed:** `IMAGE_PLACEHOLDERS.md` and `IMAGE_PLACEHOLDERS_TREE.md` (temporary tracking files).

---
