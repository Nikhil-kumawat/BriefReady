<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07080C,45:4F46E5,100:8B5CF6&height=190&section=header&text=BriefReady&fontSize=58&fontColor=ffffff&fontAlignY=38&desc=Evidence-First%20Client%20Brief%20Studio%20%E2%80%A2%20Zero%20Hallucinations&descAlignY=62&descSize=18" width="100%" alt="BriefReady Banner" />

<!-- Typing Tagline -->
<a href="https://briefready-ui.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&duration=2800&pause=1000&color=A78BFA&center=true&vCenter=true&width=640&lines=Turn+vague+client+requests+into+auditable+briefs.;Every+confirmed+claim+is+cited+verbatim.;Unstated+details+stay+%22To+be+confirmed%22.;Zero+backend.+100%25+offline-ready." alt="Typing SVG" />
</a>

<p>
  <a href="https://briefready-ui.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-briefready--ui.vercel.app-7C3AED?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" /></a>
  <a href="https://github.com/Nikhil-kumawat/BriefReady"><img src="https://img.shields.io/badge/SOURCE-GitHub-18181B?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <img src="https://img.shields.io/badge/OFFLINE--FIRST-100%25_Client--Side-10B981?style=for-the-badge" alt="Offline Ready" />
  <img src="https://img.shields.io/badge/HALLUCINATIONS-ZERO-F43F5E?style=for-the-badge" alt="Zero Hallucinations" />
</p>

<br/>

**A zero-hallucination client brief generator and scope auditor for freelancers, agencies, and small delivery teams.**  
Paste one messy email, Slack, or WhatsApp request and instantly get **Confirmed** facts with verbatim quotes, flagged **Unclear** wording, **Missing** decisions, an editable brief, a deliverables checklist, and prioritised client questions.

</div>

---

## Core Features

| Feature | How It Works |
| :--- | :--- |
| **Inline Evidence View** | Highlights exact source phrases directly inside the original pasted message (`Confirmed` in emerald, `Unclear` in amber). Click any quote to filter the audit list. |
| **Anti-Hallucination Guardrail** | `enforceGrounding()` checks every extracted claim against the raw input. Any unverified quote is automatically downgraded to `MISSING` / `To be confirmed`. |
| **Vague-Term Scanner** | Flags subjective words like `modern`, `simple`, `ASAP`, `quickly`, `clean`, and `budget is tight` using a deterministic lexicon—even in offline mode. |
| **Editable Brief & Checklist** | Inline-editable fields auto-saved to `localStorage`. Unresolved items stay clearly tagged **`To be confirmed`**. |
| **Prioritised Client Questions** | Generates P1–P3 follow-up questions with a live, copyable plain-text/WhatsApp message preview. |
| **Instant Export** | One-click **Copy `.md`**, **Download `.md`**, and **Download `.txt`** with zero account or backend setup. |

---

## Architecture & Grounding Pipeline

```mermaid
flowchart LR
    A[Raw Client Request] --> B{Engine Mode}
    B -->|Default · Offline| C[Deterministic Lexicon & Slot Scanner]
    B -->|Optional · Gemini API| D[Structured JSON Extraction]
    D --> E[Merge w/ Deterministic Baseline]
    C --> F[enforceGrounding Verifier]
    E --> F
    F -->|Quote not found verbatim| G[Downgrade → MISSING / TBC]
    F -->|Quote verified| H[resolveEvidenceSpans Highlighter]
    H --> I[Audit List · Editable Brief · Checklist · P1-P3 Questions]
    I --> J[(localStorage + .md / .txt Export)]
```

### Core Technical Choices

| Layer | Implementation | Why |
| :--- | :--- | :--- |
| **Runtime** | Single-file `index.html` (HTML5 + Vanilla JS + Tailwind CDN) | Zero build step, instant Vercel deploy, works locally offline |
| **Citation Engine** | `findCitationRange()` exact substring → whitespace-normalized fallback | Guarantees claims link back to real text |
| **Overlap Solver** | `resolveEvidenceSpans()` prioritizes `UNCLEAR` before slicing `CONFIRMED` | Prevents broken nested `<mark>` tags |
| **Persistence** | Browser `localStorage` (`briefready.studio.v10`) | Private by default—client messages never leave the device |
| **Optional LLM** | Gemini API (user-supplied key, memory only) | Never required for core workflow or live demos |

---

## BriefReady vs. Alternatives

| Tool / Approach | Hallucination Control | Setup | Auditability | Best For |
| :--- | :---: | :---: | :---: | :--- |
| **Raw ChatGPT / LLM Prompt** | ❌ Invents scope & dates | None | ❌ No quote diff | Brainstorming |
| **Manual Doc / Notion Template** | ✅ Human-written | Manual | ⚠️ Manual comments | Established agencies |
| **Heavy PM / CRM Suites** | ⚠️ Variable | Auth + DB + setup | ⚠️ Activity logs | Large teams |
| **BriefReady** | **✅ Quote-checked + TBC** | **Static / 0-setup** | **✅ Click-to-filter spans** | **Freelancers & small teams** |

---

## Quick Start

1. **Try it live:** Open **[briefready-ui.vercel.app](https://briefready-ui.vercel.app)**
2. **Run locally:**
   ```bash
   git clone https://github.com/Nikhil-kumawat/BriefReady.git
   cd BriefReady
   # Open index.html in any modern browser — no npm install needed.
   ```

---

## Known Limitations & Roadmap

- [ ] **Stale-state guard:** Automatically clear or dim the previous audit when the input text or preset changes.
- [ ] **Reply-loop parser:** Paste the client's reply to auto-resolve `To be confirmed` fields.
- [ ] **JSON export & share links:** Add structured JSON export alongside `.md` / `.txt`.

---

<div align="center">

Built solo by **[Nikhil Kumawat](https://www.linkedin.com/in/nikhilcse/)**  
<sub>MIT License · Single-file architecture · Zero tracking</sub>

</div>
