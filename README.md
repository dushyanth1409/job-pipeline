<div align="center">

# 🎯 The Honest Job-Application Pipeline

**An AI system that applies to jobs for me — and is mechanically incapable of lying about my skills.**

*This is a project showcase. The source code is private — see [why](#-wheres-the-code) below.*

</div>

---

## The problem

Job hunting as an engineer is a strange loop: you spend hours tailoring documents for
screening algorithms that reject most candidates in milliseconds. Stanford's research on
[algorithmic monocultures in hiring](https://algorithmichiring.github.io/) (Bommasani et
al., 2026) shows why this matters: over 90% of employers screen with algorithms, many share
the same few vendors, and screening judges **per-position keyword coverage** — so honest
terminology alignment matters, and the same candidate can be systemically rejected
everywhere by identical pipelines.

So I automated my applications. But automation created a second, worse problem.

## The real problem

An LLM tailoring a CV will happily invent the skill the job asks for. It reads perfectly,
it boosts match scores — and it's a lie you'll be quizzed on in the interview. Every
"AI resume tool" has this failure mode. Prompt instructions ("don't fabricate!") reduce it;
none eliminate it, because the model is grading its own homework.

My design rule:

> **The model proposes, the code disposes.**
> Nothing enters my CV that my profile can't prove.

## Architecture

```mermaid
flowchart TD
    A["🕗 Scheduler<br/>(nightly, cron)"] --> B["🔍 Job Search<br/>LinkedIn + pluggable sources"]
    B --> C["📄 JD Extraction<br/>requests + headless-browser fallback"]
    C --> D["🧠 Fit Analysis + Skill Classification<br/>lightweight LLM · score 0–100<br/>every requirement: EXACT / SYNONYM / ADJACENT / MISSING"]
    D --> E{"score ≥ gate?"}
    E -- "no" --> F["⏭️ skip + log<br/>(missing skills still recorded)"]
    E -- "yes" --> G["🛡 Code-side Verification<br/>every claimed mapping checked against<br/>profile text — unproven claims downgraded"]
    G --> H["✍️ CV Tailoring<br/>stronger LLM, bound by the verified contract"]
    H --> I["💌 Cover Letter<br/>same contract, German business format"]
    I --> J["🖨 LaTeX → PDF<br/>2-page budget enforced at compile time"]
    J --> K["🕵️ Output Fact-Check<br/>JD-aware fabrication tripwires"]
    K --> L["🗂 SQLite Tracker<br/>outcomes · ATS vendor · cost · dedupe"]
    L --> M["📬 Notify<br/>Telegram / email summary"]
```

## The honesty engine

The core innovation is a two-layer verification system between the AI and my documents.

**Layer 1 — classification with a trust gate.** Every requirement extracted from the job
description is classified against my real profile:

| Status | Meaning | Example (JD → my profile) | What the CV may do |
|---|---|---|---|
| `EXACT` | same skill, same name | "Python" → "Python" | use freely |
| `SYNONYM` | same skill, different name | "unit testing" → "pytest" | use the JD's term **verbatim** |
| `ADJACENT` | related, transferable, *not* the same | "I2C" → "SPI, UART" | emphasise *my* skill, never claim the JD's term |
| `MISSING` | nothing related | "Rust" → — | **omit entirely** |

Then the gate: every `SYNONYM`/`ADJACENT` mapping must cite profile text that **actually
exists** — verified mechanically, fragment by fragment. A mapping the model can't back
with real evidence is downgraded to `MISSING`. The model does not get to vouch for itself.

```mermaid
sequenceDiagram
    participant JD as Job Description
    participant LLM as Model (proposes)
    participant V as Verifier (disposes)
    participant CV as CV Writer

    JD->>LLM: "requires unit testing, CAN bus"
    LLM->>V: unit testing = SYNONYM of "pytest" ✎
    LLM->>V: CAN bus = SYNONYM of "CAN drivers" ✎
    V->>V: "pytest" found in profile ✔
    V->>V: "CAN drivers" NOT in profile ✘
    V->>CV: unit testing → allowed verbatim
    V->>CV: CAN bus → downgraded to MISSING, omit
```

**Layer 2 — output tripwires.** After generation, every concrete technical term in the CV
and cover letter is checked against my profile — including a *dynamic* blocklist built from
the specific JD's `ADJACENT`/`MISSING` terms, so even niche technologies outside any static
lexicon get caught. In testing, a deliberately planted fabrication was flagged on every
attempt.

## Measured results (real runs)

| Metric | Value |
|---|---|
| Cost per fully tailored, fact-checked application | **~$0.06** |
| One unattended overnight run | 236 listings found → 20 processed → 20 application-ready, ~21 min |
| Fit-score stability across 5 runs on the same JD | 82, 82, 82, 82, 78 |
| Fabrications reaching final documents | **0** across all verified runs |
| Honest coverage on a real Bosch JD | 15/20 requirements usable verbatim + 3 adjacent, only 2 true gaps |

Every API call logs its token usage; every job logs its cost; a `--stats` dashboard shows
response rates by score band and by ATS vendor (the monoculture signal from the Stanford
research — am I being systemically rejected by one vendor's pipeline?).

## The part I like most: it tells me what to learn

Skills classified `MISSING` are recorded for **every** analysed job — even skipped ones —
and aggregated into a ranked gap report:

```
Most-requested skills you don't have yet (across tracked applications):

  1. sdv concepts          x-    e.g. Bosch
  2. autosar               x-    e.g. ...
  3. iso 26262             x-    e.g. ...

These are honest gaps — the long-term fix is learning them, not phrasing around them.
```

The pipeline doesn't just apply for me. It turns the market's rejections into a curriculum.

## Engineering details I'll happily discuss

- Two-model economy: a lightweight model for structured extraction (scoring,
  classification), a stronger one only for writing — ~30% cheaper per job with measured,
  logged token costs
- Repost deduplication via normalized JD content hashing (URL dedupe misses reposts)
- ATS vendor detection from application URLs (Workday, SuccessFactors, Greenhouse, …)
- LaTeX compilation with a page-budget check and orphan-proof headings
- Outcome tracking designed for humans: fuzzy `--mark bosch --outcome interview`,
  re-runs can never overwrite recorded outcomes
- Fragment-wise evidence matching (compound citations verified piece by piece),
  noise filtering for soft traits and job conditions, and why each of those
  calibrations exists — every one was tuned against a real failure observed in logs

## 🔒 Where's the code?

The source is private, deliberately. This project is my own competitive edge in a job
market that this very README explains — and the design was hard-won through many
calibration cycles I'd rather walk you through in person than hand out.

**If you're a recruiter or engineer who wants to verify it's real:** I'll gladly do a live
walkthrough — run it on a job description of your choosing and explain any module in as
much depth as you like. That conversation is worth more than the code anyway.

---

<div align="center">
<sub>Built by <a href="https://dushyanth1409.github.io">Dushyanth Yadanaparthi</a> — out of frustration, into a system. 🛠️</sub>
</div>
