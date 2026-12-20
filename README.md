### Liam Richardson

Customer engineer in Munich. I sell AI to European enterprises, then make sure it actually works. Nearly six years in technical presales (APIs, conversational AI, product analytics), M.Sc. from TUM, native German and English.

---

#### Liam OS: the assistant that runs my working day
*Private repository. Live demo on request.*

Customer and colleague asks reach me through mail, chat and meetings, across a few dozen accounts, and some used to slip. Liam OS reads those sources, finds every ask, drafts the answer and checks it before I see it. It never sends anything on its own.

![Liam OS in demo mode with fictional data](assets/liam-os-today.png)
<sub>Demo mode, fictional companies.</sub>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  S["Mail, chat, meeting notes,<br/>CRM, calendar"] --> D["Detection agents<br/>one per source, read-only"]
  D --> L[("Ask ledger")]
  L --> R["Research and draft agent<br/>claims table with sources"]
  R --> G{"Quality gate<br/>separate model, sees only<br/>ask, draft and claims"}
  G -- fail --> F["Repair"] --> G
  G -- pass --> W["Write guard<br/>one draft, approved text only"]
  W --> M(["I review and send"])
  M -. "what I actually sent" .-> R
```

**First month, measured** (25 Nov to 18 Dec 2026)

| | |
|---|---|
| Asks found | 117, across 34 accounts |
| Real asks, by my own labels | at least 91% (97% if the ones I dropped count as real) |
| Replies sent after my review | 44 |
| Cost and time per run | about $7 and 11 minutes; scheduled three times a day, 34 runs (it only runs while my Mac is awake) |

**Design decisions**

| Decision | Why |
|---|---|
| The quality gate is a separate model that never sees how the draft was made | A drafter grading its own work passes its own mistakes. |
| A write guard swaps in the approved text before any draft is saved | Instructions hidden in an email cannot change the recipient or the wording. |
| Drafts only, never a send | A wrong answer to a customer costs more than a late one. |
| Headless Claude Code jobs instead of an API key inside the app | No secrets in the app; each job gets only the tools it needs. |
| Local first; data is never committed | Customer content stays on my machine. |

**What I would change next:** recall is unmeasured (nobody labels the asks it missed), so a weekly hand-labelled sample comes first. Edits to sent drafts are not logged yet. $7 a run is too much for detection, which a smaller model can do. And it should run in the cloud, not on a laptop.

---

#### Presales skills on Claude Code
*Private, part of my notes system.* [Dex](https://github.com/davekilleen/dex) is an open-source agent system on Claude Code; I added skills for presales work:

- **Deal gate:** asks the qualification questions one at a time, checks my answers against live CRM data, and counts "I think so" as a no.
- **Handover check:** co-built with two colleagues for all EMEA customer engineers. It decides who onboards a closed deal and drafts the handover document.
- **Video studio:** turns a call recording into a short prospect video.
- **Talk tracks:** a library of lines that records which ones landed with customers.

---

#### Side projects (public)

- [flux-brand-check](https://github.com/liamnoahrichardson-hash/flux-brand-check): Python on the FLUX image API. First live run: German text right in 4 of 4 images; my colour metric needs calibrating against human ratings.
- [cv-as-code](https://github.com/liamnoahrichardson-hash/cv-as-code): my CV built like software; the build fails if a figure has no source.

**How I work with AI:** Claude Code writes most first drafts. I design the system, read and debug the code, and own what ships. Nothing reaches a customer without my review.

[LinkedIn](https://linkedin.com/in/liam-r-546039a6)
