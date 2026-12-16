# aeadj: An Expression a Day: Japanese

🗓️ Last change: 2026/12/16

**Milestone: 1,000 expressions — v1.2.0**

A bilingual dictionary of Japanese expressions based on the project *An Expression a Day: Japanese (AEAD)*.

> Expressions that arise in the moment, one each day—recorded with immediacy and insight.

## 🌐 Available Resources

- [JSON Data](./aead.json)
- [AEAD Reference Books](./build/index.html) — ten 100-entry booklets in HTML and PDF
- [AEAD Search](https://aead-search.onrender.com/) — a searchable digital dictionary
- [AEAD Widget](https://yamagen.github.io/aead-widget/) — daily and random expressions with audio playback
- [AEAD Widget Repository](https://github.com/yamagen/aead-widget)
- [Zenodo](https://doi.org/10.5281/zenodo.20782437) — archived releases (latest: v1.2.0)
- [Generation and Release Procedure](./README-generate.md)

---

## Keywords

Japanese language education, Japanese expressions, immediate expressions, immediate grammar, immediate language use, spoken Japanese, Japanese conversation, contrastive explanation, language learning, bilingual dictionary, digital dictionary, AEAD, Process Grammar Model

---

## 📘 Overview

**AEAD (An Expression a Day)** is a bilingual digital dictionary of immediate Japanese expressions, one recorded each day.

On December 16, 2026, the collection reached the milestone of 1,000 entries.

Each entry documents an expression in context, with bilingual translations, usage examples, linguistic notes, and, where applicable, adjusted forms and alternative expressions.

The project focuses on language as it is used in the moment, including spontaneous reactions, context-dependent interpretations, ellipsis, and interpersonal adjustment.

The collection is available as structured JSON data, searchable web resources, and ten open-access reference booklets in HTML and PDF formats. The PDF booklets can also be used offline.

---

## 🔍 Intended Uses

- Japanese learners: Discovering expressions used naturally in real-life speech
- Linguists: Studying immediacy, ellipsis, sentence-final structures, and expression patterns
- Developers: Applying expression patterns to language models or dialogue systems
- Educators: Introducing immediacy in language and communication styles

---

## 📐 Format

All expressions are stored in a single file: [`aead.json`](./aead.json).

Each entry is a JSON object representing one Japanese expression, annotated with bilingual metadata, usage examples, linguistic notes, and optional cultural notes. Field availability may vary across entries.

| Key | Description |
| --- | --- |
| `date` | Date of entry (e.g., `"2025.04.17"`) |
| `date-history` | History of entry dates (optional) |
| `day` | Day of the week (e.g., `"Thu"`) |
| `number` | Serial number of the entry |
| `index` | Index label for referencing |
| `title` | English title of the expression |
| `expression-ja` | Japanese expression with optional ruby annotation |
| `roman-ja` | Romanized Japanese reading |
| `expression-en` | English translation of the expression |
| `variants-ja` | Alternative expressions in Japanese (optional) |
| `variants-en` | English translations of alternative expressions (optional) |
| `img-sub` | Image file name (optional) |
| `example-ja` | Example sentence or dialogue in Japanese |
| `example-roman` | Romanized example sentence or dialogue (optional) |
| `example-en` | English translation of the example |
| `example-mp3` | Audio file for the example dialogue (optional) |
| `distractors` | Alternative choices for quiz generation (optional) |
| `notes-ja` | Linguistic notes in Japanese |
| `notes-en` | Linguistic notes in English |
| `column-ja` | Cultural or anecdotal note in Japanese (optional) |
| `column-en` | Cultural or anecdotal note in English (optional) |
| `adjusted-expression-ja` | Adjusted form in Japanese |
| `adjusted-expression-en` | Adjusted form in English |
| `tags-ja` | Tags in Japanese |
| `tags-en` | Tags in English |
| `intent-ja` | Communicative intention in Japanese |
| `intent-en` | Communicative intention in English |

### 🧩 Notes vs Column

- **notes** provide linguistic or grammatical insights, including meaning, pragmatics, and immediate grammar.
- **column** offers cultural background, anecdotes, or emotional context.

### Ruby Annotation and Quiz Markers

Ruby annotations use the notation `(漢字:かな)`.

Asterisks may be used to mark target expressions in examples for quiz generation. These markers are removed when generating the reference booklets, while the source JSON retains them.

The fields `example-roman`, `example-mp3`, and `distractors` support the planned development of interactive learning activities and are being introduced progressively.

## 📌 Example

The following is a partial illustration based on entry No. 1000.

```json
{
  "number": 1000,
  "expression-ja": "まだまだこれから",
  "expression-en": "We're just getting started",
  "example-ja": "A「とうとう1000ですね」 B「いやいや、*まだまだこれから」",
  "example-roman": "A: Toutou sen desu ne. B: Iya iya, mada mada kore kara"
}
```

> Note: Earlier entries may use legacy field names, such as `roman` instead of `roman-ja`. Field names will be unified in future revisions.

---

## 📚 Reference Books

The 1,000-entry collection is organized into ten booklets.

| Volume | Entries | HTML | PDF |
| ---: | --- | --- | --- |
| 1 | 001–100 | [HTML](./build/AEAD-001-100.html) | [PDF](./build/AEAD-001-100.pdf) |
| 2 | 101–200 | [HTML](./build/AEAD-101-200.html) | [PDF](./build/AEAD-101-200.pdf) |
| 3 | 201–300 | [HTML](./build/AEAD-201-300.html) | [PDF](./build/AEAD-201-300.pdf) |
| 4 | 301–400 | [HTML](./build/AEAD-301-400.html) | [PDF](./build/AEAD-301-400.pdf) |
| 5 | 401–500 | [HTML](./build/AEAD-401-500.html) | [PDF](./build/AEAD-401-500.pdf) |
| 6 | 501–600 | [HTML](./build/AEAD-501-600.html) | [PDF](./build/AEAD-501-600.pdf) |
| 7 | 601–700 | [HTML](./build/AEAD-601-700.html) | [PDF](./build/AEAD-601-700.pdf) |
| 8 | 701–800 | [HTML](./build/AEAD-701-800.html) | [PDF](./build/AEAD-701-800.pdf) |
| 9 | 801–900 | [HTML](./build/AEAD-801-900.html) | [PDF](./build/AEAD-801-900.pdf) |
| 10 | 901–1000 | [HTML](./build/AEAD-901-1000.html) | [PDF](./build/AEAD-901-1000.pdf) |

The booklets are generated from `aead.json` using jq, HTML, and Vivliostyle. See the [generation procedure](./README-generate.md) for details.

---

## 📦 Release History

| Version | Date | Entries | DOI |
| --- | --- | ---: | --- |
| v1.0.0 | 2026-06-21 | 800 | [DOI](https://doi.org/10.5281/zenodo.20782438) |
| v1.1.0 | 2026-09-15 | 900 | [DOI](https://doi.org/10.5281/zenodo.22760403) |
| v1.2.0 | 2026-12-16 | 1,000 | [DOI](https://doi.org/10.5281/zenodo.25285308) |

Version 1.2.0 marks the 1,000-entry milestone and was published on Zenodo on December 16, 2026.

**Concept DOI (all versions):** https://doi.org/10.5281/zenodo.20782437

### Recommended Citation

Yamamoto, H. (2026). *An Expression A Day (AEAD): A Structured Collection of Immediate Expressions in Japanese* (Version 1.2.0). Zenodo. https://doi.org/10.5281/zenodo.25285308

---

## ⚖️ License

- Repository software: MIT License.
- Expression data (`aead.json`): [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- HTML and PDF booklets: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) for editions released under the revised licensing policy.

The expression data and newly licensed booklets may be shared, adapted, translated, and redistributed, including for commercial purposes, provided that appropriate attribution is given and adapted materials are distributed under the same or a compatible license.

Previously released materials remain available under their original licenses.

Copyright © 2026 Hilofumi Yamamoto.

---

## 🔮 Future Plans

- Continued collection of immediate Japanese expressions beyond the 1,000-entry milestone
- Expansion of audio resources and example dialogues
- Interactive learning activities and quizzes
- Integration with the d4e learning environment
- Development of **AEAD: A CUB for Teachers** (*A Classroom Use Book for Teachers*)
- Development of **AEAD: A CUB for Students** (*A Classroom Use Book for Students*)
- Development of classroom activities and oral assessment resources
- Continued research on immediate language use and the Process Grammar Model (PGM)

The A CUB project aims to extend AEAD from a reference resource into classroom practice. Teacher and student materials will be generated from shared structured data, with PDF editions available for offline use.

---

## 👤 Author

- Hilo Yamamoto, Ph.D., Institute of Science Tokyo
