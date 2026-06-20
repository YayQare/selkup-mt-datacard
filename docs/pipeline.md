# Pipeline: from shelf scan to deployed translator

This document walks the full path a Selkup word takes from a 1980s dictionary page to a Telegram reply. It is the concrete instance of the generic loop all my projects share: **intake → processing with verification → metric-gated release.**

```mermaid
flowchart LR
    A[Print dictionaries\narchival texts] --> B[Scan intake\nquality triage]
    B --> C[ABBYY FineReader Pro\ncustom Selkup language]
    C --> D[Transcription QA\n>95% accuracy gate]
    D --> E[Category sheets\nanimate / pronouns / ipfv / ...]
    F[Speaker elicitation\n410 dialogue triggers,\nlocal-history Q&A] --> E
    E --> G[Master table\n'strings for the translator']
    G --> H[Normalization\nconfusables, macrons, dedup]
    H --> I[xlsx2jsonl\nOpenAI / YandexGPT formats]
    I --> J[Fine-tuning\nllama-lite @ Yandex Cloud]
    J --> K[Translate Narym Selkup\nTG / VK / OK bot, web, app]
    K -. new words from users .-> E
```

## Stage notes

**Scan intake.** Sources arrive as mixed-quality scans: clean offset print, dot-matrix-era reprints, photographed pages. Triage decides per-batch FineReader settings; hopeless fragments are queued for manual keying instead of fighting the OCR.

**Custom recognition language.** Stock "Russian" profiles destroy Selkup text: macron vowels (*ā*) get split or dropped, ӄ collapses into к, stress marks become noise. The fix is a user-defined language: explicit character inventory, pattern training on real glyph shapes, and a dictionary built incrementally from already-verified rows. Full method: [low-resource-ocr-profiles](https://github.com/YayQare/low-resource-ocr-profiles).

**The >95% gate.** Every OCR batch is sampled against the source image; a batch below threshold goes back for profile retraining rather than into the master table. Accuracy is cheaper to buy at this stage than to debug later as "the model spells ӄ three different ways."

**Normalization that actually matters for training:**

| Problem | Example | Policy |
|---|---|---|
| Unicode confusables | ӄ (U+04C4) vs қ (U+049B) | one canonical codepoint per phoneme |
| Combining vs precomposed | а + U+0304 vs ā | NFC, precomposed where available |
| Stress marks | а́ in citation forms | kept in Selkup, stripped from Russian side |
| Variant spellings | speaker-by-speaker variation | variants preserved as alternatives (`ā, аӽа́`), not silently merged |

**Two output formats, one source of truth.** The master table compiles into both fine-tuning schemas (see [formats.md](formats.md)); direction-swapping for the dictionary framing is mechanical, so RU→SEL and SEL→RU never drift apart.

**Feedback loop.** The deployed bot reports usage ("34 new words added, 3,498 translations") and community additions flow back into the category sheets — the corpus is an operated system, not a frozen artifact.
