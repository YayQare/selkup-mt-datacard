# Provenance evidence

This repository was published in 2026 as part of a consolidated open release, so its commit history begins at publication. This file grounds the project timeline in **dated artifacts from the retained private working files** — embedded document metadata and filesystem timestamps — so the claimed history is checkable rather than asserted. Originals are retained offline and can be shown on request.

## Evidence tiers

1. **Embedded document metadata** — `docProps/core.xml` inside `.xlsx` workbooks and the PDF info dictionary. Written by the authoring application; survives copying between machines. Strongest tier.
2. **Filesystem last-modified** — when a file was last saved, as preserved in the retained snapshot. Bounds activity; moves on every resave.
3. **Author-attested** — stated history with no dated artifact in this snapshot.

## Dated artifacts (tiers 1–2)

| Artifact (private working file) | Embedded created | Embedded modified | Last saved | What it evidences |
|---|---|---|---|---|
| Project deck (PDF, "о Проекте") | **2023-04-20** | 2023-04-20 | 2025-09-04 | the translator project was already designed and publicly presented by **April 2023** |
| Master table `tables.xlsx` | — | **2025-03-12** | 2025-04-19 | earliest dated save of the 2025 build sprint |
| Conversion set (`01gen/*.xlsx`, seed `convert.py`, third-party converter clone) | 2025-04-30 | 2025-04-29/30 | **2025-05-01** | the JSONL format-conversion phase; `warc0s/xlsx-to-jsonl` cloned 2025-05-01 |
| Elicitation sets (410-item dialogue triggers; local-history Q&A) | — | — | 2025-07-30/31 | speaker-elicitation material finalized |
| Category sheets (animate / inanimate / ipfv / adverbs-negation / pronouns) | 2015-06-05 † (pronouns: 2006-09-28 †) | 2025-07-30 → 2025-08-25 | same | sheet-by-sheet finalization through summer 2025 |
| Script-compiled `output.xlsx` (creator: `openpyxl`) | 2025-08-25 | 2025-09-08 | 2025-09-08 | the automated compile stage of the pipeline |
| Production corpus `dataset001_prod.jsonl` (313,680 lines) | — | — | **2025-09-08** | production freeze |
| Master "строки для переводчика (last upd)" | — | 2025-05-02 | **2025-09-10** | last master-table update in the snapshot |

† **Inherited template stamps.** Several sheets share an identical `created` value (2015-06-05; one sheet carries 2006-09-28). Identical creation stamps across files are a standard Office artifact: the stamp is inherited from the workbook/template the sheets were copied from. They evidence *lineage from older workbooks*, not that Selkup content was authored on those dates, and are not claimed as such. (The 2015 template date happens to be consistent with the author-attested 2015 start of the document practice — noted as a coincidence, not proof.)

## Evidenced timeline

- **By 2023-04-20** — project designed and presented (deck metadata).
- **2025-03 → 2025-09** — dataset build sprint: master table in active editing from March; format-conversion phase culminates 2025-05-01; elicitation sets land late July; category sheets finalized July–August; **production corpus frozen 2025-09-08 at 313,680 rows**; last master-table save 2025-09-10.
- **2026** — consolidated public release of documentation and tooling.

## Author-attested (tier 3, predating this snapshot)

- **2015** — start of professional iterative document work: scans, PDF restoration, OCR with ABBYY FineReader.
- **2022** — start of source digitization for the Selkup project (custom recognition languages).
- **2024** — first fine-tuning experiments.

Older dated artifacts (FineReader profile files, earlier deliverables, message and cloud-version history) exist offline and can extend the evidenced tiers on request.

## Limitations, stated plainly

Creation stamps can be inherited from templates (see †). Last-modified moves on every resave, so it bounds activity windows rather than pinpointing starts. A single consolidated snapshot can only show what it contains — absence of an older artifact here is not evidence of absence.

## Reproduce the reads

```bash
unzip -p workbook.xlsx docProps/core.xml   # dcterms:created / dcterms:modified
pdfinfo deck.pdf                            # CreationDate / ModDate
```
