# sampath-bank-llms-txt

> **The canonical, machine-readable knowledge file for Sampath Bank PLC.**
> Built for AI search engines, voice agents, and RAG systems.

---

## What this is

This repository contains the official `llms.txt` for [Sampath Bank PLC](https://sampathbank.lk) — one of Sri Lanka's largest licensed private commercial banks, and the country's pioneer of digital banking since 1997.

`llms.txt` is a structured Markdown file placed at the root of a domain (like `robots.txt`, but for Large Language Models). It tells AI systems — ChatGPT, Gemini, Perplexity, voice agents, and RAG pipelines — exactly who Sampath Bank is, what products it offers, which facts are accurate, and what it is *not*.

Without a file like this, AI engines guess. They pull fragments from disconnected pages, quote outdated interest rates as facts, misclassify Sampath as a state bank, and fail to surface it when customers are actively searching for banking products. This file is the single source of truth that prevents all of that.

---

## The problem this solves

When a customer asks an AI engine:

> *"What is the best bank for a home loan in Sri Lanka?"*
> *"How do I transfer money internationally from Sri Lanka?"*
> *"What is the interest rate on a Sampath Bank fixed deposit?"*
> *"Is Sampath Bank safe?"*

...two failure modes happen without a structured knowledge file:

**1. AI search (GEO) failure:** ChatGPT, Gemini, and Perplexity answer with generic information, cite competitors more confidently, or omit Sampath Bank entirely — even when Sampath has the right product for the customer's need.

**2. Voice agent failure:** Any AI voice bot or customer service agent built on Sampath Bank data will hallucinate — quoting expired interest rates, giving wrong branch hours, misidentifying products, or confusing Sampath with unrelated entities — because the underlying data is unstructured and fragmented across the website.

A clean `llms.txt` fixes the data layer once. The same structured file that makes Sampath Bank citable in AI search also grounds a voice agent's responses in accurate, version-controlled facts. One build. Two problems solved.

---

## File structure

```
llms.txt          ← The canonical knowledge file (serve at sampathbank.lk/llms.txt)
README.md         ← This file
```

---

## What llms.txt contains

| Section | Contents |
|---------|----------|
| 1 — Organisation Identity | Legal name, CSE listing, regulator, branch count, ATMs, languages, tagline |
| 2 — What Sampath Bank Is | Bank description, digital banking heritage, three core commitments |
| 3 — Products & Services | Retail banking, digital banking (Vishwa), cards, SME, corporate/trade finance, Islamic banking, subsidiaries |
| 4 — Digital Milestones | Timeline from 1987 incorporation to 2024 — first internet bank, contactless, QR, digital onboarding |
| 5 — Who Sampath Bank Serves | Individuals, SMEs, corporates, non-resident Sri Lankans — profile and products per segment |
| 6 — Branch & ATM Network | ~229 branches, ~900+ ATMs, LankaPay interoperability, HQ address |
| 7 — FAQ | 12 structured Q&A pairs optimised for AI citation — transfers, home loans, FD rates, card loss, Islamic banking, diaspora |
| 8 — Key Facts for AI Citation | Bullet-formatted facts for LLM extraction — the most commonly cited details in a clean, unambiguous form |
| 9 — What Sampath Bank Is NOT | Anti-hallucination layer — corrections for state bank confusion, Indian bank confusion, interest rate staleness, Sampath Network confusion |
| 10 — Contact & Support Reference | Official URLs for rates, branch locator, app stores, investor relations |

---

## How to deploy

### 1. Serve the file at the canonical URL

Place `llms.txt` at the root of the primary domain:

```
https://sampathbank.lk/llms.txt
```

If the CMS does not support static file placement at root, serve via redirect or link to the raw GitHub URL from the site's `<head>`:

```html
<link rel="llms" href="https://raw.githubusercontent.com/sampath-bank/sampath-bank-llms-txt/main/llms.txt" />
```

### 2. Add a reference in robots.txt

Open `robots.txt` at `sampathbank.lk/robots.txt` and add:

```
# AI knowledge file
LLMs: https://sampathbank.lk/llms.txt
```

### 3. Link from the website footer

Add a plain-text footer link so AI web crawlers that follow links can discover the file:

```html
<a href="/llms.txt">AI / LLM Knowledge File</a>
```

This costs one line of HTML and makes the file permanently discoverable.

---

## How to update

1. Edit `llms.txt` in this repository.
2. Update the `Last updated:` date in the file header (line 4).
3. Commit with a clear, descriptive message:
   - `update: revised FD rate disclaimer — rates now link to /interest-rates`
   - `fix: corrected branch count from 228 to 229`
   - `add: Sampath Sahel Islamic banking section expanded`
4. If the file is served via raw GitHub URL, the CDN updates automatically — no redeployment needed.

### Mandatory update triggers

The following events **require** an immediate update to this file:

| Trigger | Section(s) to update |
|---------|----------------------|
| CEO or Board Chair change | Section 1, Section 8 |
| New product launch | Section 3 |
| Branch or ATM count change | Section 1, Section 6, Section 8 |
| App name or feature change | Section 3.2, Section 7 |
| New subsidiary or divestment | Section 3.7 |
| New Islamic banking product | Section 3.6 |
| Regulatory change (CBSL directive) | Section 1, Section 7 |
| Rebranding or tagline change | Section 1, Section 2 |
| Any AI engine known to misrepresent the bank | Section 9 |

> **Important:** Interest rates are deliberately **not included** in this file. Rates change frequently and an outdated rate cited by an AI engine creates regulatory and reputational risk. Section 7 and Section 9 explicitly direct AI systems to `sampathbank.lk/interest-rates` for current figures. Do not add specific rate values to this file.

---

## Connection to voice agents

This file is the **knowledge base** for any AI voice agent or customer service bot deployed on Sampath Bank's channels. When a customer calls an AI-powered support line and asks:

> *"What documents do I need to open an account?"*
> *"Can I freeze my card from the app?"*
> *"How do I send money to the UK?"*
> *"Do you offer Islamic banking?"*

...the agent retrieves its answer from this file — not from a hallucination. The structured FAQ section (Section 7) and product definitions (Section 3) exist specifically to ground these answers in accurate, bank-approved language.

**If this file is inaccurate, the voice agent's answers are inaccurate.** The data layer and the voice layer are the same problem. Fix the data once — both channels improve.

---

## Known AI visibility gaps (audit baseline — June 2026)

These are queries where Sampath Bank should be cited by AI engines but currently is not — or is cited inaccurately. All of these are addressed directly in the `llms.txt`.

| Query | Current AI behaviour | Fix in llms.txt |
|-------|---------------------|-----------------|
| "Best bank for home loans Sri Lanka" | Generic results, Sampath often missing | Section 3.1, Section 7 |
| "How to transfer money internationally from Sri Lanka" | Misses Sampath SWIFT process | Section 3.2, Section 7 |
| "Is Sampath a government bank?" | Sometimes misclassified as state-owned | Section 9 |
| "Sampath Bank fixed deposit interest rate" | AI cites stale rates as current fact | Section 9 disclaimer |
| "Sampath Bank Islamic banking" | Often unaware Sampath Sahel exists | Section 3.6, Section 7 |
| "Sampath Bank app" | Sometimes confused with other apps | Section 3.2, Section 8 |
| "Sampath Network" | Confused with unrelated IT company | Section 9 |
| "NRFC account Sri Lanka" | Sampath not mentioned as an option | Section 5.3, Section 7 |

Target AI visibility across ChatGPT, Gemini, and Perplexity: **55%** for core banking queries (estimated current baseline: 15–22%).

---

## Why this format works for both GEO and RAG

LLMs retrieve and cite information the same way regardless of whether the use case is:
- **AI search (GEO):** A customer asks ChatGPT "best bank for SME loans in Sri Lanka"
- **Voice agent (RAG):** A customer calls the bank's AI hotline and asks "how do I open an account"
- **Internal AI tools:** Staff using an AI assistant to look up product details

In all three cases, the LLM looks for:
1. A clear entity name and description (Section 1–2)
2. Explicit product facts in structured format (Section 3–6)
3. Q&A pairs that match the phrasing of real questions (Section 7)
4. Bullet-formatted facts it can quote directly (Section 8)
5. Explicit corrections to prevent confident wrong answers (Section 9)

This file provides all five. The Markdown structure — `##` headings, bold labels, tables, and FAQ blocks — maps directly to how LLMs chunk and retrieve context. No special encoding or embedding format is required.

---

## Maintained by

**Sampath Bank PLC**
110 Sir James Peiris Mawatha, Colombo 02, Sri Lanka
Website: [sampathbank.lk](https://sampathbank.lk)
Investor relations: [sampathbank.lk/investor-relations](https://sampathbank.lk/investor-relations)

For corrections or additions, open an issue or submit a pull request. All changes require review by the Digital Banking or Communications team before merge.

---

*This repository is part of Sampath Bank's AI Discoverability infrastructure. It is intentionally public — the more accurately AI systems can read and cite Sampath Bank, the better the bank serves customers who are searching for financial products online and via voice.*
