# Awesome AI Agent Skills

🤖 [AI Agents Directory — all major agents available now](AGENTS.md)

![Status](https://img.shields.io/badge/status-curated-brightgreen) ![Focus](https://img.shields.io/badge/focus-AI%20agents-blue) ![License](https://img.shields.io/badge/license-MIT-green)

> A curated list of AI agent skills, tools, and resources.

Premium AI agent skills: https://www.agensi.io/creators/ahmad-hasnain

An agent is only as useful as the skills it can call. This list organizes agent skills by the job they do, explains what good looks like in each category, and helps you choose a small, reliable set instead of collecting tools you never use.

## Table of Contents

- [How to Use This List](#how-to-use-this-list)
- [Criteria for Inclusion](#criteria-for-inclusion)
- [How to Choose a Skill](#how-to-choose-a-skill)
- [Coding Agents](#coding-agents)
- [Video and Content Agents](#video-and-content-agents)
- [Research Agents](#research-agents)
- [Business Agents](#business-agents)
- [Data Agents](#data-agents)
- [Design Agents](#design-agents)
- [Prompt Engineering](#prompt-engineering)
- [Agent Frameworks](#agent-frameworks)
- [MCP Tools](#mcp-tools)
- [Learning Resources](#learning-resources)
- [Starter Skill Stacks](#starter-skill-stacks)
- [Contributing](#contributing)
- [License](#license)

## How to Use This List

1. Start from the outcome you want, not the tool you saw advertised.
2. Pick one category and read what good looks like there.
3. Trial a skill on a small, real task with a known answer.
4. Keep it only if it saves time without hiding its work.
5. Document how you invoke it so future runs are repeatable.

## Criteria for Inclusion

A skill belongs here when it meets most of these tests:

- [ ] It solves one clear job well
- [ ] Inputs and outputs are documented
- [ ] It fails loudly instead of guessing silently
- [ ] It can be tested on a small example
- [ ] Permissions it needs are stated plainly
- [ ] It is maintained or stable enough to rely on
- [ ] It does not require handing over unrelated data

### Red Flags

| Signal | Why it matters |
|---|---|
| Vague promises | You cannot test vague claims |
| No examples | Integration cost stays hidden |
| Excess permissions | Risk without benefit |
| No error behavior | Failures become silent corruption |
| Locked output format | Hard to chain with other skills |

## How to Choose a Skill

| Question | What to look for |
|---|---|
| What exactly goes in? | A schema or clear examples |
| What exactly comes out? | Structured, reusable output |
| How do I verify it? | Logs, sources, or diffs |
| What can it touch? | Least-privilege access |
| What does failure look like? | Clear errors and retries |
| What does it cost to run? | Predictable pricing or local option |

Score candidates 1–5 on fit, reliability, transparency, and cost. Choose the highest total, not the longest feature list.

## Coding Agents

Skills that read, write, test, and review code.

| Skill type | Does | Watch out for |
|---|---|---|
| Codebase explorer | Maps files and dependencies | Stale indexes |
| Bug fixer | Reproduces, patches, tests | Fixes without reproduction |
| Test writer | Adds unit and edge-case tests | Tests that mirror bugs |
| Refactor assistant | Renames and restructures safely | Behavior changes |
| Code reviewer | Flags risks in a diff | Style noise over substance |
| Docs writer | Explains modules and APIs | Invented behavior |
| Migration helper | Upgrades frameworks step by step | Big-bang changes |

Good practice: require a failing test before a fix, and a diff you can read before anything merges.

## Video and Content Agents

Skills for scripts, editing, captions, and publishing.

| Skill type | Does | Watch out for |
|---|---|---|
| Script writer | Hooks, structure, calls to action | Generic filler |
| Caption generator | Timed, readable subtitles | Name and term errors |
| Clip finder | Finds strong moments in long video | Context-free cuts |
| Thumbnail assistant | Concepts and variants | Misleading imagery |
| Repurposer | Turns one video into posts and shorts | Duplicate content |
| Voiceover helper | Narration drafts and timing | Robotic delivery |

Good practice: keep a human approval step before publishing anything public.

## Research Agents

Skills that gather, compare, and cite information.

| Skill type | Does | Watch out for |
|---|---|---|
| Web researcher | Searches and summarizes sources | Uncited claims |
| Literature mapper | Groups papers by theme | Missing key work |
| Competitor tracker | Watches product and pricing pages | Outdated snapshots |
| Fact checker | Verifies claims against sources | Cherry-picked evidence |
| Interview synthesizer | Themes from transcripts | Losing minority views |

Good practice: every factual claim in the output should trace to a source you can open.

## Business Agents

Skills for operations, sales, and support.

| Skill type | Does | Watch out for |
|---|---|---|
| Inbox triager | Sorts and drafts replies | Sending without review |
| Meeting summarizer | Decisions, owners, deadlines | Invented commitments |
| CRM updater | Logs calls and next steps | Duplicate records |
| Proposal writer | Drafts from your templates | Wrong pricing |
| Support assistant | Answers from your help docs | Confident wrong answers |
| Invoice chaser | Polite payment reminders | Tone mistakes |

Good practice: draft-first workflows beat auto-send until accuracy is proven.

## Data Agents

Skills that query, clean, and explain data.

| Skill type | Does | Watch out for |
|---|---|---|
| SQL writer | Turns questions into queries | Wrong joins |
| Data cleaner | Fixes formats and duplicates | Silent data loss |
| Chart builder | Picks honest visualizations | Misleading axes |
| Anomaly spotter | Flags unusual changes | Alert fatigue |
| Spreadsheet analyst | Formulas and pivots | Broken references |

Good practice: show the query and row counts alongside every answer.

## Design Agents

Skills for layouts, assets, and brand consistency.

| Skill type | Does | Watch out for |
|---|---|---|
| Layout generator | Page and section structures | Cookie-cutter results |
| Icon and asset maker | Consistent visual elements | Licensing questions |
| Brand checker | Fonts, colors, spacing rules | Over-strict rules |
| Accessibility reviewer | Contrast and hierarchy checks | Automated-only audits |
| Prototype builder | Clickable flows from briefs | Unbuildable designs |

Good practice: give the agent your design tokens so output matches your system.

## Prompt Engineering

The skill underneath every other skill.

- [ ] State the role, task, and audience
- [ ] Provide examples of good output
- [ ] Specify format: table, JSON, checklist, prose
- [ ] Add constraints: length, tone, what to avoid
- [ ] Ask for uncertainty to be flagged, not hidden
- [ ] Iterate one variable at a time

| Technique | Use it when |
|---|---|
| Few-shot examples | Format is easier to show than describe |
| Step-by-step reasoning | The task has hidden sub-steps |
| Self-check pass | Accuracy matters more than speed |
| Role framing | Tone and expertise need anchoring |
| Output schema | Another tool consumes the result |

## Agent Frameworks

Frameworks wire models, tools, memory, and control flow together.

| Building block | Question it answers |
|---|---|
| Planner | What steps, in what order? |
| Tool registry | What can the agent call? |
| Memory | What persists between runs? |
| Guardrails | What must never happen? |
| Evaluator | Did the run actually succeed? |
| Logger | Can a human replay the run? |

Choose a framework by how clearly it exposes these blocks, not by demo videos.

## MCP Tools

Model Context Protocol tools expose data and actions to agents through a standard interface.

| Tool category | Examples of capability |
|---|---|
| Files | Read, search, and organize documents |
| Databases | Query tables with guardrails |
| Browsers | Fetch and extract web pages |
| Calendars | Check availability, draft events |
| Code hosts | Issues, pull requests, search |
| Messaging | Draft and route notifications |

Safety checklist for any MCP tool:

- [ ] Read-only by default where possible
- [ ] Scoped credentials, never your master password
- [ ] Logs of every action taken
- [ ] A kill switch you can reach quickly

## Learning Resources

| Resource type | Best for |
|---|---|
| Official model docs | Accurate capability limits |
| Framework tutorials | First working agent |
| Evaluation guides | Measuring quality honestly |
| Security checklists | Permissions and prompt injection |
| Community showcases | Ideas worth adapting |

Learn in this order: prompting, one framework, tool design, evaluation, then multi-agent systems.

## Starter Skill Stacks

| Persona | First three skills |
|---|---|
| Solo developer | Code reviewer, test writer, docs writer |
| Creator | Script writer, caption generator, repurposer |
| Founder | Researcher, meeting summarizer, proposal writer |
| Analyst | SQL writer, data cleaner, chart builder |
| Designer | Layout generator, brand checker, prototype builder |

## Contributing

Suggest additions through an issue with the category, the job the skill does, and evidence it meets the inclusion criteria. Write descriptions in your own words. Entries that read like advertisements will be asked to revise.

## License

Released under the MIT License. Share and adapt this list with attribution.
