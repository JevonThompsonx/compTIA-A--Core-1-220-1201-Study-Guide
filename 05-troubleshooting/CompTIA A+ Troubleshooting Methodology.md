---
tags: [study/comptia/a]
created: 2026-05-12
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Network Tools]] · [[POST and Boot Errors]] · [[Troubleshooting Hardware]] · [[Troubleshooting Printers]]

# CompTIA A+ Troubleshooting Methodology

The CompTIA troubleshooting methodology is a standardized 6-step process. ~29% of Core 1 questions are troubleshooting-based. **Memorize the order** — exam asks "what comes next" in scenarios.

## The 6-Step Methodology

| Step | Action | Key Questions |
|------|--------|---------------|
| 1 | **Identify the Problem** | Ask user "What changed?" Backup data. Gather logs. |
| 2 | **Establish a Theory** | Question obvious (Is it plugged in?). List probable causes. |
| 3 | **Test the Theory** | Confirm or deny each probable cause. If theory wrong, establish new one. |
| 4 | **Plan of Action** | Plan fix + identify side effects. Implement solution. |
| 5 | **Verify Functionality** | System works? Prevent recurrence. |
| 6 | **Document Findings** | Write cause, fix, steps. Help next tech. |

## Common Exam Traps

- **Step 1 != "ask the user what's wrong"** — it's "identify the problem" by gathering info, duplicating issue, questioning user
- **Step 2 != "replace the part"** — you theorize first, then test
- **Step 5 != "assume it works"** — you must **verify** full functionality
- **Step 6 is always last** — documentation is never optional

## Scenario Application

| Scenario | Step to Prioritize |
|----------|-------------------|
| User says "internet broken" | Step 1: Ask "What changed?" Check link lights |
| PC won't POST, fans spin | Step 2: Theory = bad RAM/GPU seating |
| Printer jams after paper change | Step 2: Theory = wrong paper weight/type |
| Intermittent network drops | Step 3: Test with known-good cable |
| After fix, user says "it works" | Step 5: Verify + test edge cases |
| Ticket closed without notes | **Wrong** — Step 6 documentation required |

## CompTIA Exam Anchors

- **Memorize the 6-step order** in sequence — most common exam question type
- Step 1: Identify problem (ask user, backup data)
- Step 2: Establish theory (question obvious)
- Step 3: Test the theory
- Step 4: Plan + implement
- Step 5: Verify full functionality
- Step 6: Document findings
- **Never skip steps** — the exam tests methodology adherence

> **TL;DR:** 6 steps in order: Identify → Theory → Test → Plan → Verify → Document. Exam tests "what's next?" scenarios. Never skip verification or documentation.
