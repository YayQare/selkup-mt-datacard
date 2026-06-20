# Selkup MT Corpus — Datasheet

**313,680 Russian ↔ Narym Selkup translation pairs**, built to fine-tune the first neural machine-translation model for Narym Selkup — a critically endangered Southern Samoyedic language of the Ob river basin (Tomsk region, Western Siberia).

The fine-tuned model powers **Translate Narym Selkup** — a translator delivered as a Telegram / VK / OK bot with web and mobile clients.

> **What this repository is:** the public datasheet (documentation) for the corpus — methodology, composition, QA, and known limitations, following the *Datasheets for Datasets* convention (Gebru et al., 2021).
> **What it is not:** the corpus itself. The data is built from community sources and print dictionaries and is not redistributed here; access requests are considered case by case.

---

## 1. Motivation

Narym Selkup has no commercial MT support and a speaker base measured in dozens. The goal was practical, not academic: give the community and learners a working translation tool on the platforms they already use (Telegram, VK, OK), and in the process produce a reusable, well-documented parallel corpus.

## 2. Composition

| Slice | Content | Notes |
|---|---|---|
| Lexical pairs | RU↔Selkup dictionary entries | Largest slice; both directions generated from a master table |
| Nouns | animate / inanimate, by semantic sheet (e.g. `son.an`) | Sheet-per-category Excel sources |
| Pronouns | by person/number (`1sg`, …) incl. emphatic forms (*мат онэ́к*) | |
| Verbs | imperfective sets (`ipfv.intr`, …) with stem + suffix columns | Light morphological tagging (e.g. suffix `-шп`) carried alongside pairs |
| Adverbs, negation, formulas | particles, set phrases (*ā, аӽа́* — "no/not") | |
| Sentence pairs | full sentences, incl. colloquial and local-history material | e.g. *мой дед работал у Колчака → ман аҗӓм у́җеӽа Колча́кнан* |
| Elicitation sets | 410-item conversational trigger set; 60+ local-history Q&A prompts (Narym territory lore) | Used for speaker elicitation and conversational testing of the bot |

**Format of record:** one pair per row, source category preserved through the pipeline. Final training files are JSONL in two schemas (see [`docs/formats.md`](docs/formats.md)):

- **YandexGPT fine-tuning format** — `{"request": [system, user], "response": ...}` — used for the production model (fine-tuned `llama-lite` on Yandex Cloud Foundation Models);
- **OpenAI messages format** — `{"messages": [system, user, assistant]}` — bidirectional RU↔Selkup dictionary framing, with train/validation split.

## 3. Collection & processing pipeline

Full pipeline description: [`docs/pipeline.md`](docs/pipeline.md). In short:

1. **Sources.** Print dictionaries and archival texts (scans of varying quality), plus direct community/speaker elicitation.
2. **OCR.** ABBYY FineReader Pro with **custom user languages** built for the Selkup Cyrillic inventory (macrons *ā*, stress marks, ӄ ӷ ӽ ҷ җ ӈ ӓ ӧ ӱ). Methodology published separately: [low-resource-ocr-profiles](https://github.com/YayQare/low-resource-ocr-profiles).
3. **Normalization.** Unicode confusable unification (e.g. Cyrillic **ӄ U+04C4** vs **қ U+049B** — visually near-identical, fatal for training if mixed), macron/stress policy, whitespace and punctuation canon.
4. **Structuring.** Category sheets (animate, pronouns, ipfv, …) merged into a master table ("strings for the translator"), kept under review with speakers.
5. **Conversion.** Master table → JSONL via project CLI ([docflow-toolbox](https://github.com/YayQare/docflow-toolbox) `xlsx2jsonl`), with dedup and validation passes.
6. **Verification.** Multi-pass review; OCR transcription accuracy held **above 95%** against reference checks before rows enter the master table.

## 4. Uses

- Fine-tuning the production MT model behind *Translate Narym Selkup* (deployed).
- Dictionary-style lookup (the OpenAI-format slice frames the model as a bidirectional RU↔Southern-Selkup dictionary).
- Conversational testing via the elicitation sets.

**Out-of-scope uses:** the corpus is not a balanced linguistic sample; it skews lexical. It should not be treated as a representative text corpus of Selkup speech, nor used to make demographic claims about speakers.

## 5. Distribution, ethics, maintenance

- **Distribution:** not publicly redistributed. The language community's material is involved; reuse requests are evaluated individually.
- **Ethics:** data documents a living endangered language; tooling exists to serve its speakers first. No personal data of speakers is included in training rows.
- **Maintenance:** the master table is a living document ("last upd" snapshots); the bot's vocabulary grows with community additions.

## 6. Provenance

| Period | Stage | Evidence |
|---|---|---|
| 2022 → | source digitization, custom OCR profiles | author-attested |
| **by 2023-04** | project designed and publicly presented | deck PDF metadata, created **2023-04-20** |
| 2024 | first fine-tuning experiments (OpenAI-format and YandexGPT-format runs) | author-attested |
| **2025-03 → 2025-09** | dataset build sprint: master table, format conversion (May), elicitation sets (July), category sheets (Jul–Aug) | embedded xlsx metadata + file timestamps |
| **2025-09-08** | production corpus `dataset001_prod` frozen at 313,680 rows; model deployed to the bot | file timestamps |
| 2026 | this datasheet prepared for public release | — |

Full dated-artifact table, evidence tiers, and stated limitations: [**PROVENANCE.md**](PROVENANCE.md). Original working files are retained and can be shown on request.

*This repository was published in 2026 as part of a consolidated open release of internal work; commit history begins at publication.*

## License

Documentation in this repository: **CC BY 4.0**. The corpus itself is **not** covered by this license (see §5).
