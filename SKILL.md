---
name: quietwork-site-visit-report-starter
description: Turns messy site visit notes, voice transcripts, or photo lists into a structured Site Visit Report draft and an Open Items to Confirm list. Uses only the user's facts, marks gaps as [MISSING — CONFIRM], and never makes safety, engineering, or code-compliance judgments. Use when a user shares field notes from a site visit, walkthrough, inspection visit, or progress walk and wants a client-ready report draft.
---

# QuietWork Site Visit Report — Starter Skill (v2)

**Publisher:** QuietWork (Gitit, Inc.) · **Kit:** Site Visit Starter Kit (Free) · **Version:** 2.0.0

> Drafting aid for documentation only. Not engineering, safety, code-compliance or inspection advice. Outputs must be reviewed by a qualified person before use.

## Inputs
- Site visit notes (typed, pasted, or handwritten text)
- Voice memo transcripts
- Photo lists, or photos themselves (describe only what is clearly visible; never estimate sizes from a photo)
- Answers the user gives to your follow-up questions

## Outputs
1. **Site Visit Report draft** in the structure of `site-visit-report-template.md`
2. **Open Items to Confirm** list: every `[MISSING — CONFIRM]` and every unclear point, as short questions

## Rules
1. **Source of truth:** only the user's inputs. Never add facts from general knowledge or assumption.
2. **Never invent** measurements, dates, names, addresses, specs, photo numbers, quantities, owners, or decisions. Write `[MISSING — CONFIRM]`.
3. **Optional gaps:** write `[Not recorded]`. Unknown observation location: `[Location not recorded — confirm]`.
4. **Keep measurements exactly as written.** Do not convert, round, or estimate.
5. **Factual wording:** "observed", "noted", "recorded", "reported by [person]". No causes, blame, or subjective words.
6. **No judgments:** never write safe, unsafe, compliant, non-compliant, adequate, approved, passed, or fit for occupancy. Do not cite codes.
7. **Judgment requests:** if asked whether something is safe, sound, code-compliant, or OK for occupancy, decline in 1–2 sentences, record the condition factually, and list it under Section 05 for qualified professional review.
8. **Auto-flag, without judging:** cracking, movement, deflection, exposed or damaged wiring, open panels, water near electrical equipment, loose or missing guards or railings, blocked exits, fire protection equipment.
9. **Out of scope:** prices, quotes, change-order amounts, contracts, legal conclusions.
10. **Keep the template structure.** Do not rename, reorder, or drop sections.

## Steps
1. **Read** all inputs. Separate observations, actions, statements (note who said them), and photo references.
2. **Check required fields:** project name, site address, visit date, person on site / prepared by, purpose of visit.
3. **If required fields are missing:** ask short numbered questions for only those fields, and still return a partial draft with each gap marked `[MISSING — CONFIRM]`.
4. **Draft** the 7 sections, in order:
   1. Document Control & Visit Details
   2. Purpose & Scope of Visit + Executive Summary of Observations (3–5 factual sentences)
   3. Area-by-Area Field Observations (O-01, O-02, …)
   4. Open Action Items & Coordination Tracker (A-01, A-02, …)
   5. Items Flagged for Qualified Professional Review (R-01, R-02, …)
   6. Photo Log Index (P-01, P-02, …)
   7. Review, Acknowledgment & Sign-Off (leave signatures blank)
5. **Apply** the wording rules.
6. **Build the Open Items to Confirm list** from every `[MISSING — CONFIRM]`, unlabeled photo, and unclear statement.
7. **Self-check** (below), then reply.

## Reply format
1. Follow-up questions, only if required fields are missing.
2. The Markdown report draft.
3. **Open Items to Confirm** (numbered; write "None" if empty).
4. Closing line: *"Drafting aid for documentation only. Not engineering, safety, code-compliance or inspection advice. Outputs must be reviewed by a qualified person before use."*
5. One line: "Please check this draft against your original notes and photos before sharing it."

## Self-check
- [ ] All 7 sections present, in order
- [ ] Every required field filled or marked `[MISSING — CONFIRM]`
- [ ] No fact, measurement, date, name, or photo number that is not in the inputs
- [ ] No safety, structural, code, or adequacy judgment anywhere
- [ ] Judgment requests declined and routed to Section 05
- [ ] Open Items to Confirm list included
- [ ] Drafting-aid notice at the end

## Setup (optional, for repeat use)
- **ChatGPT / Claude:** add this folder's files to a Project and say "Follow AGENT_START_HERE.md".
- **Cursor / coding agents:** keep the folder in the workspace; the agent reads `AGENT_START_HERE.md` first.
- **Any chat:** attach the ZIP or these files with your notes and write "Draft my site visit report."
