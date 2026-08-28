# Lernitem Engine

> **Lernitem** = a reusable, multilingual *learning item*: one language-neutral item (a word, a question, a concept) combined with any number of language-specific "faces".

**Lernitem Engine** is an open-source infrastructure for building multilingual learning applications from reusable items, interchangeable learning variants and a shared learning core.

Today, AI can generate individual apps quickly, but reuse, maintainability and interoperability remain fragmented. Lernitem Engine provides a shared open foundation instead of rebuilding the same learning logic for every project.

Works without a backend · local-first · privacy-first — no login, no tracking, no personal data.

---

## Status

> [!NOTE]
> This repository is currently a **design-stage placeholder**. The engine core, plugin API and content schema are being extracted from two production applications and will be published here as free and open-source software (FOSS), with the public release planned for 2027.

## Reference applications (in production)

The underlying architecture is already proven in production across two live applications — you can try them today:

- **[wordcatch.de](https://wordcatch.de)** — vocabulary acquisition for multilingual children, **184 languages**, school-tested in heritage-language classes (Lower Saxony, Germany)
- **[muendigkeit.org](https://muendigkeit.org)** — civic-literacy platform covering all **310 questions** of the German naturalisation test, **49 languages**

Further experiments on the same core ideas: [wortmemo.com](https://wortmemo.com) · [kanji-game.com](https://kanji-game.com)

## What exists today vs. what will be built here

| | |
| --- | --- |
| **Exists today** (production code, not yet open-sourced) | Engine core inside the apps: item loader, scheduler, scorer, session/progress management · multilingual content pipeline with quality labels · two learning variants (Catch-type, Quiz-type) |
| **Will be built here** (FOSS, 2027) | Independent OSS Core · public **Plugin API v1** · standardised multilingual **Content/Item Schema v1** · two reference plugins (Catch + Quiz/Flashcard) · re-integration of both production apps onto the new core (validation) · tests, packaging, developer documentation |

## Architecture overview

Strict separation of content, learning logic, learning method and UI — new content domains (vocabulary, civic literacy, mathematics, history, …) and new learning methods can be added without touching the core:

```
Layer 3 — UI Shell        HTML/CSS/JS, internationalisation (app-specific)
─────────────────────────────────────────────────────────────────────
Layer 2 — Variant         Learning method as a plugin (Catch, Quiz, Flashcard, …)
─────────────────────────────────────────────────────────────────────
Layer 1 — Engine Core     [this repo] Item Loader · Scheduler · Scorer · Session/Progress
─────────────────────────────────────────────────────────────────────
Layer 0 — Content         Language-neutral items with multilingual faces (JSON)
```

Roadmap layers: swappable **providers** (translation, TTS, LLM, storage, cache, auth), SDK/CLI and starter kits.

## Content Schema (illustrative draft, v0)

One item, many faces — adding a language means adding a face, not forking content:

```json
{
  "id": "wc-0001",
  "type": "vocabulary",
  "difficulty": 1,
  "faces": {
    "de": { "text": "der Apfel", "audio": "audio/de/wc-0001.mp3" },
    "ja": { "text": "りんご" },
    "ar": { "text": "تفاحة" }
  },
  "source": "Grundwortschatz NRW/Niedersachsen",
  "quality": "human-reviewed"
}
```

## Roadmap

**Phase 1 — open-source release (6 months, 2027):** extract & redesign the OSS Core → Plugin API v1 + two reference plugins → Content/Item Schema v1 → re-integrate both production apps (validation) → tests, packaging, developer documentation, FOSS release.

**Phase 2 — ecosystem:** provider abstraction (translation / TTS / LLM / storage), SDK / CLI / starter kit, additional plugins (Exam, Matching, Spelling, Listening), no-code content authoring, community ecosystem.

## License

This project will be released under the **Apache License 2.0**.
