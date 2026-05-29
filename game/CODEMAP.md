# CompTIA A+ Quiz — Codemap

**Last Updated:** 2026-05-25
**File:** `CompTIA A+ Quiz.html` (3388 lines, single-file HTML/CSS/JS)
**Purpose:** Interactive quiz for CompTIA A+ Core 1 (220-1201) exam preparation
**Questions:** 335 across 5 domains
**Dependencies:** None (zero-dependency, no build, no backend)

---

## File Layout

```
game/
├── CompTIA A+ Quiz.html         — Main application (self-contained)
├── CompTIA A+ Quiz.md           — Readme / usage guide
├── CompTIA A+ Quiz.html.backup  — Backup before edits
└── CODEMAP.md                   — This file
```

---

## Architecture Overview

Single-file static HTML application. Runs offline from `file://` protocol. No network, no database, no build step.

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  START SCREEN │    │  QUIZ SCREEN  │    │ RESULTS SCREEN│
│  (config)     │───▶│  (active)     │───▶│  (summary)    │
│  mode/set/    │    │  questions    │    │  score/domains│
│  domain/size  │    │  answers      │    │  review links │
└──────────────┘    └──────────────┘    └──────────────┘
       ▲                                        │
       └────────────── Back To Menu ────────────┘
```

### Screen Flow

1. **Start Screen** (`#start-screen`, line 398) — Configure mode/domain/size. Shows saved stats.
2. **Quiz Screen** (`#quiz-screen`, line 459) — Active question with progress bar, options, explanation (study mode).
3. **Results Screen** (`#results-screen`, line 491) — Score, domain breakdown, weak domain review links.

---

## HTML Structure (Sections)

| Element | Lines | Purpose |
|---------|-------|---------|
| `<head>` | 1–393 | Meta, CSP, title, **all CSS** |
| `#toast` | 397 | Fixed-position notification (outside all screens) |
| `#start-screen` | 398–457 | Configuration panel |
| `#quiz-screen` | 459–489 | Active quiz with question/options/explanation |
| `#results-screen` | 491–519 | Score, domain breakdown, review links |
| `<script>` | 522–3218 | **All JS**: data, state, logic, events |

---

## CSS Architecture

### Variables (`:root`, line 9–23)

| Variable | Value | Usage |
|----------|-------|-------|
| `--bg` | `#0b1020` | Body background |
| `--panel` | `#121931` | Card/section backgrounds |
| `--border` | `#2c3868` | Borders |
| `--text` | `#ecf1ff` | Primary text |
| `--muted` | `#9fb0dd` | Secondary text |
| `--accent` | `#7c9cff` | Primary accent |
| `--accent-2` | `#57d4c6` | Secondary accent |
| `--good` | `#35d07f` | Correct answer |
| `--bad` | `#ff6b7d` | Wrong answer |
| `--warn` | `#ffca5f` | Borderline score |
| `--shadow` | `0 24px 60px rgba(0,0,0,0.35)` | Card shadows |
| `--radius` | `18px` | Border radius |

### Key CSS Patterns

- **Glassmorphism**: `background: rgba(18, 25, 49, 0.94); backdrop-filter: blur(10px);` on `.hero`, `.card`, `.result-card`, `.question-card`
- **Screen toggle**: `.screen { display: none; }` / `.screen.active { display: block; }` (line 194–200)
- **Answer states**: `.option-btn.correct` (green border + bg), `.option-btn.wrong` (red border + bg) — lines 276–293
- **Explanation**: `.explanation.visible` toggle (line 310–312)
- **Toast**: Fixed position bottom-center, `z-index: 1000`, outside screen containers (line 363–379)
- **Responsive**: `@media (max-width: 640px)` reduces padding (line 381–392)
- **Progress bar**: `.progress-bar` width animated via CSS transition (line 214–219)

---

## JavaScript Architecture

### Data: `QUESTIONS` (line 563–2948)

Array of 335 question objects:

```javascript
{
  domain: "Mobile Devices",      // One of 5 domains
  question: "What does...?",      // Question text
  options: ["A", "B", "C", "D"], // 4 answer choices
  answer: 2,                      // Index of correct option (0-3)
  explanation: "Because..."       // Explanation shown in study mode
}
```

### Domain Distribution

| Domain | Count | % of Total |
|--------|-------|------------|
| Mobile Devices | 46 | 13.7% |
| Networking | 79 | 23.6% |
| Hardware | 126 | 37.6% |
| Virtualization & Cloud | 34 | 10.1% |
| Troubleshooting | 50 | 14.9% |

### State Object (line 2782–2793)

```javascript
const state = {
  mode: "study",            // "study" | "exam"
  setType: "all",            // "all" | "missed" | "weak"
  domain: "all",             // "all" | "Mobile Devices" | ...
  count: 20,                 // Questions per session (0 = all)
  questions: [],             // Current session question pool
  currentIndex: 0,           // Current position in pool
  correct: 0,                // Correct count this session
  wrong: 0,                  // Wrong count this session
  answered: false,           // Whether current question is answered
  results: []                // Per-question result objects [{id, domain, correct}]
};
```

### DOM Cache: `el` (line 2795–2819)

Pre-fetched references to 21 DOM elements:

```javascript
const el = {
  start, quiz, results,          // Screen containers
  savedStats,                     // Start screen stats row
  progressBar,                    // Quiz screen progress
  quizTitle, quizSubtitle,        // Quiz screen header
  correctPill, wrongPill, modePill, // Quiz screen stat pills
  domainBadge, questionBadge,     // Question meta badges
  questionText, options,           // Question content
  explanation, nextBtn,           // Answer feedback
  scoreText, resultSummary,        // Results screen
  resultCorrect, resultWrong, resultTotal, // Result stats
  domainBreakdown, reviewLinks     // Result breakdown
};
```

### REVIEW_MAP (line 525–561)

Domain → study note link mapping. 5 domains, 25 links total. Points to markdown files in the notes hierarchy. Used by `fillReviewLinks()` on results screen.

### Persistent Storage

- **Key**: `compTIA-core1-quiz-progress-v2` (line 523)
- **Schema**:
  ```javascript
  {
    bestScore: 85,              // Highest % achieved (null if none)
    lastScore: 72,              // Most recent % score
    missedIds: [0, 5, 12],      // Question IDs answered wrong last session
    weakDomains: ["Hardware"]   // Domains below 70% last session
  }
  ```
- **Operations**: `loadProgress()` (parse + schema validate + error handle), `saveProgress()` (serialize + error toast)

---

## Key Functions

| Function | Line | Signature | Purpose |
|----------|------|-----------|---------|
| `loadProgress()` | 2824 | `() → Progress` | Parse localStorage with schema validation. Returns default on corrupt/missing. |
| `saveProgress()` | 2841 | `(Progress) → void` | Serialize to localStorage. Error toast on failure (quota exceeded). |
| `showScreen()` | 2849 | `(name: string) → void` | Toggle screen by ID. Removes `active` from all, adds to target. |
| `showToast()` | 2854 | `(msg: string) → void` | Show fixed toast notification. Auto-hide after 3s. |
| `updateSavedStats()` | 2861 | `() → void` | Read localStorage, render stat pills on start screen. |
| `shuffle()` | 2890 | `(array: T[]) → T[]` | Fisher-Yates shuffle. Returns new array (immutable). |
| `getPool()` | 2899 | `() → Question[]` | Filter QUESTIONS by `setType` (all/missed/weak) + `domain`. Attaches `id` index. |
| `buildSession()` | 2918 | `() → boolean` | Call `getPool()`, shuffle, slice to `state.count`. Reset session counters. Returns false if empty. |
| `updatePoolPreview()` | 2935 | `() → void` | Show question count preview in start button. Disable start if pool empty. |
| `renderQuestion()` | 2957 | `() → void` | Render current question: progress bar, badges, options buttons. Error guard if question missing. |
| `answerQuestion()` | 2992 | `(choice: number) → void` | Mark answer, highlight correct/wrong, show explanation (study mode), enable next. Idempotent guard. |
| `nextQuestion()` | 3026 | `() → void` | Advance to next question or show results if done. |
| `getDomainStats()` | 3035 | `() → Object` | Aggregate results by domain: `{domain: {total, correct}}`. |
| `getWeakDomains()` | 3045 | `(stats) → string[]` | Return domains where correct/total < 0.7 (70%). |
| `updateProgressAfterSession()` | 3051 | `(score, stats) → void` | Merge session results into localStorage. Update best/last/missed/weak. |
| `fillReviewLinks()` | 3064 | `(domains: string[]) → void` | Populate review links from REVIEW_MAP. Deduplicates by label. Fallback to study hub. |
| `showResults()` | 3094 | `() → void` | Calculate score, color-code it, render domain breakdown, review links. |
| `startSession()` | 3127 | `() → void` | Entry point. Read count, build session, switch to quiz screen, render first question. |
| `syncActiveButtons()` | 3160 | `() → void` | Sync `data-mode`/`data-set`/`data-domain` attributes to button `.active` class. |

### Event Binding (lines 3134–3196)

| Line | Element | Event | Handler |
|------|---------|-------|---------|
| 3134 | `#start-btn` | click | `startSession()` |
| 3135 | `#next-btn` | click | `nextQuestion()` |
| 3136 | `#quit-btn` | click | `showScreen("start")` |
| 3137 | `#menu-btn` | click | `showScreen("start")` |
| 3138 | `#retry-all-btn` | click | Set `setType=all`, start session |
| 3143 | `#retry-missed-btn` | click | Set `setType=missed`, start session |
| 3148 | `#retry-weak-btn` | click | Set `setType=weak`, start session |
| 3154 | `#reset-progress-btn` | click | Clear localStorage, refresh stats |
| 3172 | `#mode-buttons button` | click | Update `state.mode`, sync, preview |
| 3180 | `#set-buttons .chip` | click | Update `state.setType`, sync, preview |
| 3188 | `#domain-buttons .chip` | click | Update `state.domain`, sync, preview |
| 3196 | `#question-count` | change | `updatePoolPreview()` |

### Keyboard Handler (line 3198–3213)

```javascript
document.addEventListener("keydown", (event) => {
  // Guard 1: Only active on quiz screen
  if (!el.quiz.classList.contains("active")) return;
  // Guard 2: Ignore if focus is on input/select/textarea
  if (["INPUT", "SELECT", "TEXTAREA"].includes(event.target.tagName)) return;

  // A/B/C/D → answer (only if not yet answered)
  const keyMap = { A: 0, B: 1, C: 2, D: 3 };
  if (key in keyMap && !state.answered) {
    event.preventDefault();
    answerQuestion(keyMap[key]);
  }

  // Enter/Space → next question (only if answered)
  if (["Enter", " "].includes(event.key) && state.answered) {
    event.preventDefault();
    nextQuestion();
  }
});
```

### Init Calls (lines 3383–3385)

```javascript
updateSavedStats();   // Load and display saved progress on start screen
syncActiveButtons();  // Set active class on mode/set/domain buttons
updatePoolPreview();  // Show initial question pool preview
```

---

## Security Features

| Feature | Location | Description |
|---------|----------|-------------|
| CSP meta tag | Line 6 | `default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline'; frame-ancestors 'none';` Prevents clickjacking (frame-ancestors). Needs `unsafe-inline` for inline `<style>` and `<script>` (file:// protocol). |
| localStorage schema validation | Line 2827–2834 | Type guards on every field: `typeof raw.bestScore === "number"`, `Array.isArray(raw.missedIds)`. Wraps parse in try/catch. |
| No innerHTML for user data | Lines 2862–2887, 2975–2976, 3019–3020 | All dynamic user-facing content uses `textContent` not `innerHTML`. Exception: `innerHTML` used for structured template injection with controlled content (option keys, domain boxes, review links). |
| Error boundaries | Lines 2824 (try/catch), 2959 (render guard), 2844 (save catch) | Graceful degradation on localStorage failure, missing question data. |
| Focus guard on keyboard | Line 3200 | Ignores keyboard events when focus is on `INPUT`/`SELECT`/`TEXTAREA` to prevent accidental answers while typing. |
| Toast outside screens | Line 397 | Notification element is outside all `.screen` containers, so it remains visible during screen transitions. |

---

## How to Add New Questions

1. **Open** `CompTIA A+ Quiz.html`
2. **Search** for `const QUESTIONS = [` (line 563, ends line 2948)
3. **Add** a new object **before** the closing `];` at line 2780, with trailing comma:

```javascript
{
  domain: "Hardware",                // Must match one of 5 domains exactly
  question: "What is the purpose of thermal paste in a computer system?",
  options: [
    "To clean the CPU contacts",
    "To fill gaps between CPU and heatsink for heat transfer",
    "To glue the CPU to the motherboard",
    "To prevent electrical shorts"
  ],
  answer: 1,                         // Index of correct option (0-3)
  explanation: "Thermal paste fills microscopic gaps between CPU and heatsink to improve thermal conductivity."
},
```

4. **Update** domain count in `CompTIA A+ Quiz.md` and `CODEMAP.md`
5. **Verify** JS syntax — no trailing commas inside objects after `explanation`, ensure all 4 `options` present
6. **Test** — Open in browser, verify question appears and answer works

---

## Lessons for Future Work

1. **Single-file HTML edits**: After any edit, verify surrounding HTML is intact. Off-by-one in tag structure breaks the entire app.
2. **Toast placement**: `#toast` must be **outside** all `.screen` sections. Inside a screen it would be hidden by `display: none` on inactive screens.
3. **CSP on file://**: CSP `'self'` on `file://` protocol blocks inline scripts. Must use `'unsafe-inline'` for both `style-src` and `script-src`.
4. **HTML sections after edits**: When restoring `<section>` blocks, grep for `data-*` attributes and `id` references — easy to miss closing tags.
5. **Data attributes**: Button state sync uses `data-mode`, `data-set`, `data-domain` — keep these consistent between HTML and JS.
6. **Shuffle immutability**: `shuffle()` creates a copy — original `QUESTIONS` array is never mutated.
7. **Question IDs**: IDs are array indices assigned at `getPool()` time via `.map((q, i) => ({ ...q, id: i }))` — reordering QUESTIONS changes IDs.

---

## External Dependencies

**None.** Zero dependencies. Single-file HTML works on any modern browser from `file://` or any static server.

---

## Related Files

- `CompTIA A+ Quiz.md` — User-facing readme with usage instructions
- `CompTIA A+ Quiz.html.backup` — Original unmodified backup

### Cross-References in Notes Hierarchy

Links in `REVIEW_MAP` (line 525–561) reference markdown files in the CompTIA notes vault:
- `../../Hardware/Laptop Hardware.md`
- `../../Networking/Common Ports.md`
- `../../BIOS.md`
- `../../Cloud Computing.md`
- etc. (25 total links across 5 domains)
