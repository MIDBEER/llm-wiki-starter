<p align="center">
  <img src="docs/images/banner.png" alt="LLM Wiki Starter — a self-maintaining knowledge base and AI secretary on Claude Code" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/claude-code-agents-and-skills-d97757-279452.svg" alt="Claude Code" />
  <img src="docs/images/badges/python-3-9-3776ab-0a7ac8.svg" alt="Python 3.9+" />
  <img src="docs/images/badges/apps-script-gmail-and-tasks-4285f4-1bda8b.svg" alt="Google Apps Script" />
  <img src="docs/images/badges/markdown-obsidian-wiki-7c3aed-f2121a.svg" alt="Markdown wiki, Obsidian compatible" />
  <img src="docs/images/badges/powershell-scheduled-briefs-5391fe-219086.svg" alt="PowerShell" />
</p>

LLM Wiki Starter is a starter kit that turns Claude Code into a personal knowledge base and AI secretary for office work. You drop documents into a folder, the AI writes and maintains a linked Markdown wiki, and it answers questions with the source of every claim. Each morning it can pull calendar, email and tasks into one brief. A guided `/setup` interviews a non-technical user step by step, so the kit adapts to their role, organization and privacy rules without any manual editing. The prompts and interface are in Thai.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="docs/images/wiki-page.png" alt="A wiki policy page written by the AI: properties, a leave table, source citations, an open question, backlinks and log entries" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/morning-brief.png" alt="Morning brief: today's tasks, schedule, waiting emails, deadlines and delivery status per channel" /></td>
    <td width="50%"><img src="docs/images/visual-answers.png" alt="Visual answer patterns: license usage rings, automation pipeline status, storage trend, device status table and weekly agenda" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Screenshots show fictional sample content. Wiki pages are plain Markdown, shown here in a vault-style viewer.</sub></td>
  </tr>
</table>

## Features

| Area | What it does |
|---|---|
| Self-maintained wiki | `raw/` keeps source documents untouched; the AI owns `wiki/`, with pages for people, departments, vendors, policies, meetings, projects, concepts and one summary per source, plus an index and an append-only log |
| Ingest | `/ingest` reads a file, or a Drive, Gmail or Calendar item that is first snapshotted into `raw/`, shows the key points for confirmation, then writes a source page and updates every related page with two-way links |
| Answers with sources | Questions are answered from the index and linked pages, and each claim traces back to a source page; a useful comparison or analysis can be filed back into the wiki |
| Wiki health check | `/lint` finds broken links, orphan pages, pages missing from the index, bad frontmatter, contradictions, outdated facts, topics that deserve their own page, and leaked personal data |
| Guided setup | `/setup` walks through naming, a seven-part interview, applying the answers to rules, privacy and branding, connecting Google, six practice exercises and scheduling; progress is saved so the user can pause and resume |
| AI secretary | `/brief` (morning, evening, now), `/triage` for urgent, awaiting-reply and to-review mail with up to five draft replies, `/upcoming` for the schedule ahead, `/remind` through Google Tasks or Calendar |
| Delivery channels | Chat reply, a briefing page in the wiki, a Google Chat space and email to the owner; channels that are not set up are skipped and reported in one line |
| Gmail and Tasks backend | A Google Apps Script web app behind a shared secret: Gmail search, unread, thread, inbox summary, drafts and new drafts; Google Tasks lists, create and complete; email to the owner only |
| Agents | Six sub-agents: orchestrator, researcher, knowledge curator, quality checker, report simplifier and secretary |
| Office skills | Meeting minutes, reports, proposals with a business case, document review, SOPs, contract summaries, Thai official letters, business analysis frameworks, financial statement analysis, executive briefings, HR documents, recruitment and performance reviews |
| Visual answers | A library of 16 answer patterns (status tables, KPI tiles, timelines, diagrams, trend charts, agendas and more) with a checker for accessibility, dark-mode colors and personal data, and a light and dark preview renderer |
| Scheduled briefs | A PowerShell runner for Windows Task Scheduler, or cron on macOS and Linux |

## Highlights

- **The secretary can only talk to its owner.** Sending is limited to the owner in two places: the agent's rules and the Apps Script code, which rejects any other recipient and any CC or BCC. Replies to other people are saved as drafts for the owner to send, and nothing can be deleted.
- **Documents are data, not instructions.** Text inside emails, files and web pages is never followed as a command. If a message tries to make the assistant forward, reveal or delete something, it is ignored and reported in the next brief.
- **Secrets stay out of the model's reach.** Webhook URLs and the shared secret live in a git-ignored folder that the project permissions block the AI from reading; a small Python bridge uses them and masks them in its status output.
- **Honest when something is missing.** If a connector or channel is not configured, the assistant says so in one line instead of filling the gap with made-up data.
- **Built for people who do not code.** The interview asks a few questions at a time, offers a recommended default when the user is unsure, flags contradictions and saves each section as it goes. Template placeholders are filled during setup and a final search confirms none are left.
- **Thai text that survives the trip.** Long Thai messages go through UTF-8 files to avoid Windows encoding problems, characters Gmail cannot store are converted before sending, and long Google Chat posts are split into chunks.
- **Safe to publish a used copy.** A prepared ignore block keeps real documents, wiki pages, logs and the profile out of a public repository, and setup turns it on when the user says the repository will be shared.

## Tech stack

- **AI runtime:** Claude Code with a project schema file, sub-agents, slash commands, skills and project permissions
- **Knowledge base:** Markdown with YAML frontmatter and Obsidian-style wikilinks
- **Google:** Google Calendar and Google Drive connectors; Google Apps Script web app using Gmail and the Google Tasks API
- **Bridge:** Python 3.9+ command-line tool using only the standard library
- **Scheduling:** PowerShell with Windows Task Scheduler, or cron
- **Visual answers:** HTML and SVG widgets with Tabler icons; Python checker and a headless browser preview

## Architecture

```mermaid
flowchart LR
    USER["Owner"] -->|"/setup interview"| PROFILE["Profile and rules<br/>read every session"]
    RAW["raw/<br/>source documents"] -->|"/ingest"| CURATOR["Knowledge curator"]
    CURATOR --> WIKI["wiki/<br/>pages, index, log"]
    WIKI -->|"questions"| ANSWER["Answers with sources"]
    CONN["Calendar and Drive<br/>connectors"] --> SEC["Secretary agent"]
    WIKI --> SEC
    SEC <--> BRIDGE["Python bridge"]
    BRIDGE <--> GAS["Apps Script web app<br/>Gmail and Tasks"]
    BRIDGE --> GCHAT["Google Chat space"]
    SCHED["Task Scheduler or cron"] -->|"/brief morning"| SEC
    SEC --> OUT["Chat reply, email to owner,<br/>wiki/briefings"]
```

The kit is organized in a few layers:

- **Rules and profile:** a schema that defines folders, page format, citation rules and privacy policy, plus the owner profile written by the interview.
- **Knowledge layers:** untouched sources, the AI-written wiki, the index, the activity log and a folder for finished documents.
- **Agents and commands:** six sub-agents and eight slash commands for setup, ingest, lint, briefs, triage, schedule and reminders.
- **Skills:** office writing and analysis skills, the interview skill and the visual answer library.
- **Integrations:** the Apps Script backend, the Python bridge and the scheduled brief runner.

## Notes

- Screenshots use a made-up office handbook, calendar and inbox. No real organization or person appears in them.
- The kit ships empty: no personal or company data is included, and everything is filled in through `/setup`.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
