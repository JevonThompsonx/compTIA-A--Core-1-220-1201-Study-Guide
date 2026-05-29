---
tags: [study/comptia/a]
created: 2026-05-16
---
# CompTIA A+ Vault Guide

> Vault structure, quiz architecture, and how to add questions.

## Vault Structure

```
It-notes+/
├── CompTIA/                    # All A+ study material
│   ├── Comptia A+ Study hub.md # MAIN HUB — navigation start
│   ├── Comptia Study Guide v1.md  # 1100 series guide
│   ├── Comptia Study Guide v2.md  # 1200 series guide  
│   ├── Comptia A+ Practice test.md  # 90 Qs (1101/1102)
│   ├── Comptia A+ Practice Test v2.md  # 90 Qs (1201/1202)
│   ├── How to pass comptia a+.md  # WRAP method
│   ├── game/
│   │   ├── CompTIA A+ Quiz.html  # Interactive quiz (250 Qs)
│   │   └── CompTIA A+ Quiz.md    # Quiz documentation
│   └── Pasted image*.png       # Screenshots
├── Hardware/                   # Core 1 Domain 3
│   ├── Hardware Hub.md
│   ├── Laptop Hardware.md      # Domain 1 (shared)
│   ├── Display Types.md
│   ├── Storage Devices.md
│   └── ...
├── Networking/                 # Core 1 Domain 2
│   ├── Networking Hub.md
│   ├── Common Ports.md
│   ├── Network Devices.md
│   └── ...
└── Root notes                  # Cross-domain references
    ├── BIOS.md
    ├── POST and Boot Errors.md
    ├── CompTIA A+ Troubleshooting Methodology.md
    └── ...
```

## Quiz Architecture

- **File**: `CompTIA/game/CompTIA A+ Quiz.html`
- **Engine**: Vanilla JS — no frameworks
- **Storage**: localStorage key `compTIA-core1-quiz-progress-v2`
- **Modes**: Study (instant feedback) / Exam (results at end)
- **Sets**: All / Missed / Weak Domains
- **Filters**: Domain-specific or all domains
- **Counts**: 10 / 20 / 30 / 50 / All questions per session
- **Keyboard**: A/B/C/D select, Enter/Space advance

### Domain Distribution (Target: 250 Qs)

| Domain | Questions | CompTIA Exam Weight |
|--------|-----------|---------------------|
| Mobile Devices | 45 | ~15% |
| Networking | 65 | ~20-23% |
| Hardware | 60 | ~25% |
| Virtualization & Cloud | 30 | ~11% |
| Troubleshooting | 50 | ~29% |

## How to Add Questions

1. Open `CompTIA/game/CompTIA A+ Quiz.html`
2. Find the `const QUESTIONS = [` array (search: "const QUESTIONS")
3. Add a new object before the closing `];`:

```javascript
{
  domain: "Networking",       // One of: "Mobile Devices", "Networking", "Hardware", "Virtualization & Cloud", "Troubleshooting"
  question: "Your question text here?",
  options: ["Wrong A", "Wrong B", "Correct C", "Wrong D"],
  answer: 2,                  // 0-indexed index of correct option
  explanation: "Why this answer is correct and the others are wrong."
}
```

### Rules
- Answer must be 0-indexed (0 = first option)
- Options array must have exactly 4 strings
- Domain must match one of the 5 domain strings exactly
- Questions should map to CompTIA A+ Core 1 (220-1201) objectives
- Avoid duplicate questions

### Review Links
The `REVIEW_MAP` object maps domains to Obsidian notes for recommended review after a quiz session. To add links:

```javascript
"Domain Name": [
  { label: "Display Label", href: "../../path/to/Note.md" }
]
```

Paths are relative from `CompTIA/game/` — prefix with `../../` for vault root files.

## Exam Readiness Target

- **Green** (ready): >= 85% on all domains
- **Yellow** (close): >= 70% on all domains  
- **Red** (keep studying): < 70% on any domain

## Naming Convention

- Main hub: `Comptia A+ Study hub.md`
- Study guides: `Comptia Study Guide v[12].md`
- Practice tests: `Comptia A+ Practice Test v[12].md`
- All A+ notes: tag `#education/comptia/A`
