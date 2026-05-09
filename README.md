# Brand Copy Generator

A browser-based tool that generates platform-native marketing copy for mobile apps using the Anthropic API.

![No framework](https://img.shields.io/badge/framework-none-lightgrey?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

## What it does

Input an app description, target audience, key benefit, and tone — get conversion-optimized copy for:

- Instagram (captions + hashtags)
- TikTok (hook-first, short-form)
- App Store (keyword-rich ASO description)
- X / Twitter (punchy, within limits)

Each output includes a one-line optimization tip specific to that platform.

## Why I built this

Coming from a digital marketing background (campaign management, KPI tracking, Meta & TikTok Ads), I wanted to explore what structured prompt design could do for a real workflow problem: writing platform-specific copy at speed without losing channel nuance.

The interesting constraint was getting consistent, parseable output across different platform formats — which pushed me toward structured JSON prompting rather than freeform generation.

## How it works

Pure HTML + CSS + JavaScript. No frameworks, no build step, no backend.

Calls the Anthropic API directly from the browser. Your API key is never stored — it lives only in the input field during your session.

```
User input
    ↓
Structured prompt (app context + platform + tone)
    ↓
Anthropic API
    ↓
JSON response → rendered copy cards
```

## Getting started

1. Clone or download this repo
2. Open `index.html` in any browser
3. Enter your [Anthropic API key](https://console.anthropic.com/)
4. Fill in your app details and generate

No installation required.

## Prompt design notes

- **Role priming** — the model is scoped to mobile app copywriting with conversion expertise
- **Structured output** — responses follow a fixed JSON schema, keeping parsing reliable across runs
- **Platform-native framing** — each platform gets implicit channel guidance baked into the prompt (hashtag culture, hook-first structure, keyword density)
- **Tone injection** — user-selected tone is passed as an explicit modifier

## Project structure

```
/
└── index.html   # UI, logic, API call
└── README.md
```

## Related work

- **Potensia** — a psychological coaching web app with branching user flows, the Westside Test Anxiety Scale, and a lead capture system connected to a webhook

---

Built by [Beyza Aksungur](https://linkedin.com/in/beyzaaksungur) · MIS student at Boğaziçi University
