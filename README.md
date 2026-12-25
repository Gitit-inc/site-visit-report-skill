# Site Visit Report Skill (QuietWork)

Drop messy field notes. Your AI agent drafts the client-ready report — and marks every unverified gap `[MISSING — CONFIRM]`.

![Raw site notes to client-ready report via SKILL.md](assets/notes-to-report.png)

**QuietWork** · Built for you. Plug-and-play for your AI agent.

## What's included

The Free Starter Kit files:

| File | For | What it is |
|---|---|---|
| [`AGENT_START_HERE.md`](AGENT_START_HERE.md) | Agent | Read first. Entry point and 30-second protocol for AI agents. |
| [`SKILL.md`](SKILL.md) | Agent | The skill: rules, steps, output format, and self-check. |
| [`manifest.json`](manifest.json) | Agent | Machine-readable list of every kit file, its role, and its audience. |
| [`site-visit-report-template.md`](site-visit-report-template.md) | Both | Report structure in Markdown. This is the agent's output format. |
| [`site-visit-report-template.docx`](site-visit-report-template.docx) | Human | Editable Word report (US Letter, 7 sections, sign-off block). |
| [`README.md`](README.md) | Human | This guide. |

Also in this repo: [`LICENSE`](LICENSE) (MIT) and the preview image in `assets/`.

## Quick start

Works with Claude, Cursor, ChatGPT, or any AI agent that can read `SKILL.md` and `AGENT_START_HERE.md`.

1. **Add the folder.** Clone or download this repo, or attach the files to your agent. In Cursor, keep the folder in the workspace. In Claude or ChatGPT, add the files to a Project.
2. **Add your notes.** Share your site visit notes, voice transcript, or photos.
3. **Ask:** "Follow AGENT_START_HERE.md and draft my site visit report."

Your agent reads `AGENT_START_HERE.md`, then `SKILL.md`, and returns the report draft plus a short **Open Items to Confirm** list.

Prefer to fill it in yourself? Open `site-visit-report-template.docx` or `.md` and complete the 7 sections.

## Safety & accuracy

- **No invented facts.** The agent uses only your notes, transcripts, photos, and answers. Anything it cannot verify stays marked `[MISSING — CONFIRM]`. Optional details that were not recorded are marked `[Not recorded]`.
- **Drafting aid only.** A person reviews every draft against the original notes and photos before it goes to a client.
- **Not a sign-off.** This is not an engineering, safety, inspection, or code-compliance approval. Questions of that kind are routed to a qualified professional.

## Full Pack

The [Site Visit Report Pack ($19)](https://ai-index-26.apps.grok.bot/?utm_source=github&utm_medium=organic&utm_campaign=public_skill_repo) adds a punch list / issue log, a change-order risk summary, a client follow-up email draft, a QA self-check rubric, and worked examples.

## Contact

[info@quietwork.me](mailto:info@quietwork.me)

---

QuietWork · MIT License
