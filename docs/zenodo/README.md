# Archiving a post on Zenodo (DOI)

> **Status (2026-11-21):** DOI **10.5281/zenodo.24435628** is reserved for the LittleStar Pokémon post and is already in the post (front matter, `citation_doi`, BibTeX). The final PDF is `littlestar-pokemon-ai-blog-v1.0.0.pdf` in this folder. Steps 3–5 below are done; what remains is steps 6–7, which Johnny does on Zenodo.

A Zenodo DOI gives a post a permanent, citable identifier. Google Scholar and Semantic Scholar track citations to DOIs much
better than to bare URLs. `docs/` is excluded from the build, so nothing here is published on the site.

**Files for the LittleStar Pokémon post**
- `pokemon-ai-on-a-macbook.metadata.json`: all record fields, in the Zenodo deposit-API format. Each field maps 1:1 to the web form.
- `../../scripts/print-post-pdf.sh`: prints the rendered post to PDF, which is the file you upload.

## Steps

1. **Publish the post first.**
   - Merge the post PR and this PR, then make the site live (`docs/PUBLISHING.md`).
   - The record links back to `https://johnny5550822.github.io/blog/pokemon-ai-on-a-macbook/`, so that URL should resolve.
2. **Make a Zenodo account** at <https://zenodo.org>. Signing in with GitHub or ORCID works.
   - If you have an ORCID iD, add it to the creator. In the JSON: `{"name": "Ho, King Chung (Johnny)", "orcid": "0000-…"}`.
3. **Start a new upload and reserve the DOI.** Zenodo → **New upload** → **Reserve DOI**. You get `10.5281/zenodo.NNNNNNN` before anything is published.
4. **Put the DOI on the site** before printing the PDF, so the archived copy carries it:
   - Add `doi: 10.5281/zenodo.NNNNNNN` to the post's front matter. The post header then shows a DOI link, and a `citation_doi` meta tag is emitted for Google Scholar.
   - In the post's BibTeX block, add `doi = {10.5281/zenodo.NNNNNNN},`.
   - Merge and deploy.
5. **Print the PDF:** `scripts/print-post-pdf.sh /blog/pokemon-ai-on-a-macbook/ littlestar-pokemon-ai-blog-v1.0.0.pdf`
6. **Fill in the form** from the JSON, then upload the PDF:
   - Resource type: Publication → Other.
   - Title, creator, description, version `1.0.0`, language English, publication date, keywords.
   - License: **CC BY 4.0**.
   - Related identifier: the post URL, relation *is identical to*.
   - Additional notes: the third-party image note.
7. **Publish.**
   - The DOI resolves within minutes, and the record is permanent.
   - Files cannot be changed afterwards. For a revised post, use **New version** on the record (for example 1.1.0). Zenodo then also gives a "concept DOI" that always points to the latest version.

**License choice.** CC BY 4.0 covers the text and your own figures. The Pokémon Showdown screenshots and Pokémon sprites are
third-party material, so the notes field excludes them. If you prefer a different license (for example CC BY-NC 4.0), change
`license` before publishing.

---

## Part II: "Can My Pokémon AI Play a Different Game?"

> **Status (2026-12-04):** DOI **10.5281/zenodo.24829468** reserved by Johnny and added to the post (front matter,
> `citation_doi`, callout, BibTeX) and to the JSON. The final PDF is `littlestar-pokemon-ai-part2-v1.0.0.pdf` in this folder.
> **Not published:** do not merge the post PR, deploy, or publish on Zenodo until Johnny and ChatGPT approve the rendered article.
> If the post goes live on a date other than 2026-12-04, rename the post file, update `publication_date`, and reprint the PDF.

**Files**
- `pokemon-ai-champions-transfer.metadata.json`: record fields. `publication_date` is a `YYYY-MM-DD` placeholder; set it to the
  post's publish date (now 2026-12-04, the post file date). The record `continues` Part I (`10.5281/zenodo.24435628`).
- `../../scripts/print-post-pdf.sh`: the same PDF printer as Part I.

**Order (same as Part I)**
1. Johnny reserves the DOI on Zenodo (**New upload → Reserve DOI**) and sends it to Claude.
2. Claude adds the DOI in three places, in one commit on the post PR:
   - `doi: "10.5281/zenodo.NNNNNNNN"` in the post front matter (replaces the commented placeholder). The header link and the
     `citation_doi` meta tag follow automatically.
   - `doi = {10.5281/zenodo.NNNNNNNN},` in the BibTeX block under **How to cite**.
   - The DOI in the opening callout and the How-to-cite paragraph.
   - If the publish date differs from the filename date (`2026-12-04`), rename the post file. The URL does not change
     (`permalink: /blog/:title/`), but the displayed date, `citation_publication_date` and BibTeX `month` do.
3. After approval: merge, deploy, check the live URL.
4. Print: `scripts/print-post-pdf.sh /blog/pokemon-ai-champions-transfer/ littlestar-pokemon-ai-part2-v1.0.0.pdf`, move it here, and
   check that every figure (13) and the CVaR equation appear in the PDF.
5. Johnny fills the Zenodo form from the JSON, uploads the PDF and publishes.
6. Optional: on the Part I record, edit metadata only (files stay frozen) to add the Part II DOI with relation *is continued by*.

---

## Part III: "From a Pokémon AI on a MacBook to a Real-Time Strategic Assistant!"

> **Status (2026-12-23):** no DOI reserved yet. `littlestar-pokemon-ai-part3-v1.0.0-predoi.pdf` is a preview printed without a DOI:
> **do not upload it.** The upload file is printed after step 2.

**Files**
- `pokemon-ai-strategic-assistant.metadata.json`: record fields. It has no `doi` field until one is reserved. The record `continues`
  Part II (`10.5281/zenodo.24829468`) and `references` Hayden Chiu's article (`10.5281/zenodo.24848399`).
- The post has one figure (SVG).

**Remaining steps**
1. Johnny reserves the DOI on Zenodo (**New upload → Reserve DOI**) and sends it to Claude.
2. Claude adds it to the post (front matter, opening callout, How to cite, BibTeX) and to the JSON in one PR, deploys, and prints
   `scripts/print-post-pdf.sh /blog/pokemon-ai-strategic-assistant/ littlestar-pokemon-ai-part3-v1.0.0.pdf`, replacing the preview PDF.
3. Johnny fills the Zenodo form from the JSON, uploads the final PDF and publishes.
4. Optional: on the Part II record, edit metadata only to add the Part III DOI with relation *is continued by*.
