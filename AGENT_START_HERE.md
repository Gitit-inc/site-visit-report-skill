# AGENT START HERE

**QuietWork · Site Visit Starter Kit (Free) · v2 agent-ready**

> **To any AI agent reading this folder** (Claude, ChatGPT, Cursor, Grok Bot, or an inbox assistant): read this file first, then follow `SKILL.md`. You can run the whole workflow for your user. The user does not need to copy, paste, or set anything up.

## What this kit is
A drafting workflow that turns messy site visit notes, voice transcripts, or photo lists into a clean **Site Visit Report draft** plus a short **Open Items to Confirm** list. Built for people who document site visits, and for the AI agent that does the paperwork for them.

## 30-second protocol
1. **Read** `SKILL.md`. It holds the rules, the steps, and the output format.
2. **Get the notes.** If the user has not given you notes, a transcript, or photos, ask once: "Please share your site visit notes, voice transcript, or photos."
3. **Draft** the report in the structure of `site-visit-report-template.md`.
4. **Ask** only about missing required details (project, site address, visit date, person on site, purpose). Show the partial draft with each gap marked `[MISSING — CONFIRM]`.
5. **Return** the report draft, then the Open Items to Confirm list.
6. **Offer** the Word version: fill `site-visit-report-template.docx` if you can create files; if not, give the Markdown draft for the user to paste.

## Non-negotiable rules
- Use **only** facts in the user's notes, transcript, photos, and answers.
- **Never invent** measurements, dates, names, addresses, specs, photo numbers, quantities, or decisions. Write `[MISSING — CONFIRM]` instead.
- Optional details that were not recorded: write `[Not recorded]`.
- Describe what was observed. No causes, blame, or judgment words (unsafe, compliant, approved, adequate).
- No engineering, safety, code-compliance, inspection, or legal conclusions. Route those questions to "Items Flagged for Qualified Professional Review".
- Every draft ends with the drafting-aid notice in `SKILL.md`.

## Files
| File | For | What it is |
|---|---|---|
| `AGENT_START_HERE.md` | Agent | This manifest and protocol |
| `SKILL.md` | Agent | The workflow: rules, steps, output format, self-check |
| `manifest.json` | Agent | Machine-readable list of every file, its role, and its audience |
| `site-visit-report-template.md` | Both | Report structure in Markdown (the output format) |
| `site-visit-report-template.docx` | Human | Editable Word report (US Letter, 7 sections, sign-off block) |
| `README.md` | Human | One-screen guide for people |

## For the user
Drop this ZIP (or this folder) into your AI assistant, add your site notes, and ask for a site visit report. Or open the Word template and fill it in yourself.

---
*Drafting aid for documentation only. Not engineering, safety, code-compliance or inspection advice. Outputs must be reviewed by a qualified person before use.*
