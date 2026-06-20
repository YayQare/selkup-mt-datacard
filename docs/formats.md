# Training file formats

The same master table compiles into two JSONL schemas. Examples below use real (non-sensitive) dictionary rows from the corpus.

## 1. YandexGPT fine-tuning format (production)

Used to fine-tune `llama-lite` on Yandex Cloud Foundation Models — the model behind the deployed bot. One object per line:

```json
{"request": [
    {"role": "system", "text": "You are an ai translator. Translate the sentence into Selkup language."},
    {"role": "user",   "text": "небольшой"}
 ],
 "response": "ā варг, аӽа́ варг"}
```

Properties: single fixed system prompt; RU→Selkup direction; alternatives joined with `, ` on the response side (variant spellings are data, not noise).

Production file: `dataset001_prod.jsonl`, **313,680 lines**, UTF-8, one JSON object per line, no BOM.

## 2. OpenAI messages format (dictionary framing)

Bidirectional framing — the model acts as a RU↔Southern-Selkup dictionary. Includes a train/validation split:

```json
{"messages": [
    {"role": "system",    "content": "Ты - онлайн-словарь, который переводит с русского на южноселькупский и с южноселькупского на русский. Отвечай коротко и по делу."},
    {"role": "user",      "content": "чу́мбыка"},
    {"role": "assistant", "content": "длинненький"}
]}
```

Files: `*_train.jsonl` / `*_validation.jsonl`, split before conversion (shuffle optional, seeded when comparability across runs matters).

## Validation contract

A line is admitted to a training file only if it passes all checks (enforced by `jsonl-dedupe` in [docflow-toolbox](https://github.com/YayQare/docflow-toolbox)):

1. parses as JSON; exact schema for the declared format;
2. non-empty `user` and `response`/`assistant` payloads after trim;
3. no control characters except `\n`; valid NFC-normalized UTF-8;
4. pair-level dedup on `(user, response)` after whitespace canon;
5. direction sanity: Cyrillic-extension characters (ӄ ӽ ӷ ҷ җ ӈ ā …) expected on the Selkup side only.

Rejected lines are written to a sidecar report with the failing rule — never silently dropped.
