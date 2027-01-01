<div align="center">

<!-- Animated Gradient Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,50:6366F1,100:0F172A&height=210&section=header&text=BriefReady&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Evidence-First%20Brief%20Studio%20%E2%80%A2%20Zero%20Hallucinations&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="BriefReady Banner" />

<!-- Badges -->
<p align="center">
  <a href="https://briefready-ui.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/LIVE_DEMO-briefready--ui.vercel.app-7C3AED?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <a href="https://github.com/Nikhil-kumawat/BriefReady" target="_blank">
    <img src="https://img.shields.io/badge/REPO-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repo" />
  </a>
  <img src="https://img.shields.io/badge/OFFLINE_READY-100%25_Client--Side-10B981?style=for-the-badge&logo=shield&logoColor=white" alt="Offline Ready" />
  <img src="https://img.shields.io/badge/ZERO_BUILD-Single_HTML_File-F59E0B?style=for-the-badge&logo=html5&logoColor=white" alt="Single HTML File" />
</p>

<!-- Typing SVG Subtitle -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&duration=3000&pause=1000&color=8B5CF6&center=true&vCenter=true&width=680&lines=Turn+vague+client+requests+into+auditable+briefs.;No+quote%2C+no+confirmed.+Zero+invented+scope.;100%25+Client-Side+%E2%80%A2+Optional+Gemini+API+Guardrail." alt="Typing SVG" />
</p>

<p align="center">
  <a href="#-the-problem">Problem</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-how-it-works">Architecture</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-disclosures--author">Disclosures</a>
</p>

</div>

---

## 🎯 The Problem

Freelancers, agencies, and small delivery teams constantly receive vague project requests via chat or email:

> *"Build a modern website quickly. Needs to look clean, simple, and work nicely on phones."*

When tools or builders **silently guess** what "modern", "quickly", or "simple" means, it creates mismatched expectations, unpaid scope creep, and costly rework.

**BriefReady** refuses to invent details. It separates **Confirmed facts**, **Unclear wording**, and **Missing decisions** — backing every confirmed and unclear claim with an **exact verbatim quote** from the original request.

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%">
      <h3>🟢 Inline Evidence Highlighting</h3>
      Displays the original client message alongside the audit. Clicking any highlighted phrase (emerald for <code>CONFIRMED</code>, amber for <code>UNCLEAR</code>) filters the matching claims instantly.
    </td>
    <td width="50%">
      <h3>🛡️ Zero-Hallucination Guardrail</h3>
      Any extracted claim whose quote does not exist verbatim in the source text is automatically <b>downgraded to <code>MISSING</code></b> so assumptions never masquerade as facts.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🟡 Vague-Term Lexicon Detector</h3>
      Automatically flags subjective buzzwords like <code>modern</code>, <code>simple</code>, <code>ASAP</code>, <code>quickly</code>, <code>clean</code>, <code>scalable</code>, and <code>enterprise-ready</code> with actionable explanations.
    </td>
    <td width="50%">
      <h3>📝 Editable Brief & TBC Markers</h3>
      Generates a structured project brief using <b>only confirmed facts</b>. Unresolved fields stay explicitly marked <code>To be confirmed</code> with live inline editing and <code>localStorage</code> auto-save.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>✅ Interactive Deliverables Checklist</h3>
      Tracks confirmed deliverables separately from unresolved <code>TBC</code> placeholders. Check items off, edit inline, or add custom deliverables before sending a quote.
    </td>
    <td width="50%">
      <h3>💬 Prioritised Client Questions (P1–P3)</h3>
      Generates a short, prioritised follow-up list with a <b>live client message preview</b> ready to copy directly into Email, WhatsApp, or Slack.
    </td>
  </tr>
</table>

---

## ⚡ Generic AI Summarizer vs. BriefReady

| Capability | Generic AI Summarizers | **BriefReady** |
| :--- | :---: | :---: |
| Silently invents missing pages, budgets, or deadlines | ❌ Often | ✅ **Never (`To be confirmed`)** |
| Verifies every claim against a verbatim source quote | ❌ No | ✅ **Yes (`enforceGrounding`)** |
| Flags vague words (`ASAP`, `modern`, `simple`) | ❌ Rare | ✅ **Yes (Deterministic Lexicon)** |
| Works 100% offline with zero API keys required | ❌ No | ✅ **Yes (Single HTML File)** |
| Inline-editable brief + checklist + copyable questions | ❌ Rigid text | ✅ **Yes (Full Interactive Studio)** |
| Privacy-first (pasted requests never leave browser) | ❌ Sent to cloud | ✅ **Yes (Local by default)** |

---

## 🏗️ How It Works (Architecture)

```mermaid
flowchart LR
    A[Raw Client Request] --> B{Execution Mode}
    B -->|Default · Offline| C[Deterministic Rule & Lexicon Engine]
    B -->|Optional · Own Key| D[Gemini API JSON Extraction]
    D --> E[Hybrid Baseline Merge]
    C --> F[Anti-Hallucination Guardrail]
    E --> F
    F -->|Quote Found Verbatim| G[CONFIRMED / UNCLEAR]
    F -->|Quote Missing / Ungrounded| H[Downgraded to MISSING]
    G --> I[Inline Evidence View + Brief Studio]
    H --> I
    I --> J[Editable Brief · Checklist · P1-P3 Questions · .md/.txt Export]
```

### Guardrail Pipeline
1. **Extract & Tag:** Parses raw text for explicit deliverables, features, timelines, tech stack, and content owners.
2. **Audit Vague Language:** Scans against `VAGUE_LEXICON` to surface unmeasurable adjectives and timelines.
3. **Verify Citations (`enforceGrounding`):** Matches each cited phrase verbatim against the original input; ungrounded claims are downgraded to `MISSING`.
4. **Render & Export:** Syncs KPIs, inline evidence highlights, editable brief fields, deliverables checklist, and copyable client questions in real time.

---

## 🚀 Quick Start

### Option 1: Open Live Demo (Zero Setup)
Visit **[https://briefready-ui.vercel.app](https://briefready-ui.vercel.app)** in any modern browser.

### Option 2: Run Locally (Offline)
```bash
# Clone the repository
git clone https://github.com/Nikhil-kumawat/BriefReady.git

# Navigate into the folder
cd BriefReady

# Open index.html directly in your browser (no npm install or server needed!)
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

### Option 3: Optional AI Mode
Check **"Use Gemini API (optional, runs offline by default)"** inside the app and paste your own API key (held strictly in browser memory — never persisted or logged).

---

## 🛠️ Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/JavaScript_(ES6+)-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/LocalStorage-Persistence-6366F1?style=flat-square" alt="LocalStorage" />
  <img src="https://img.shields.io/badge/Vercel-Deployment-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
</p>

- **Architecture:** Zero-build, single-file web application (`index.html`)
- **UI & Themes:** Obsidian Dark & Lavender Light bento glassmorphism, responsive sidebar, keyboard shortcut (`Ctrl/Cmd + K` to search audit claims)
- **Exports:** One-click Copy Markdown (`.md`), Download `.md` / `.txt`, Copy Client Follow-up Message

---

## 🔒 Disclosures & Author

- **Participant / Solo Builder:** **Nikhil Kumawat** ([@Nikhil-kumawat](https://github.com/Nikhil-kumawat) · [LinkedIn](https://www.linkedin.com/in/nikhilcse/))
- **Hackathon Submission:** Built solo for **BriefReady** (MeetAndHack Final Round / We Code Coders).
- **AI & Tooling Disclosure:** The default execution path is 100% deterministic client-side JavaScript (`runDeterministicAudit`). Optional Gemini API mode uses structured JSON output at `temperature: 0` with mandatory verbatim quote verification. Tailwind CSS is loaded via CDN. All user drafts remain locally in the browser's `localStorage`.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:6366F1,100:7C3AED&height=100&section=footer" width="100%" alt="Footer Banner" />

**No quote. No confirmed. Just clear, honest project briefs.**

</div>
