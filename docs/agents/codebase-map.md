# Codebase Map

Where each file of warhammerscraper is, and what it is for. Written once by the wiki index from git's file list; add or correct
rows by hand. The last column of each table, Context, holds wiki links only.

## Section 1 — root folder

| File | What it is for | Context |
|---|---|---|
| `.gitignore` | Gitignore rules for Python cache, compiled files, and the data/images directory. | [[doc/index/warhammerscraper-root]] |
| `README.md` | Documentation for a Python tool that builds product catalog spreadsheets for Warhammer miniatures. | [[doc/index/warhammerscraper-root]] |
| `TROUBLE_LOG.md` | A log of known issues, workarounds, and gotchas encountered during development. | [[doc/index/warhammerscraper-root]] |
| `build.py` | A Python script that builds xlsx files for Warhammer factions from a registry. | [[doc/index/warhammerscraper-root]] |
| `faction_registry.py` | Python code defining data classes and a registry for loading faction product data. | [[doc/index/warhammerscraper-root]] |
| `factions.py` | The file contains a Python dictionary mapping Warhammer faction identifiers to their titles, output paths, and product lists. | [[doc/index/warhammerscraper-root]] |
| `image_pipeline.py` | A Python class that downloads product images and generates thumbnails. | [[doc/index/warhammerscraper-root]] |
| `requirements.txt` | A list of Python package dependencies with minimum version constraints. | [[doc/index/warhammerscraper-root]] |
| `worksheet_builder.py` | A Python class that writes faction product data into formatted Excel worksheets. | [[doc/index/warhammerscraper-root]] |

## Section 2 — `.claude/skills/ask-matt/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/ask-matt/SKILL.md` | Documentation for an ask-matt skill that routes users to appropriate engineering workflows. | [[doc/index/warhammerscraper-claude-skills-ask-matt]] |

## Section 3 — `.claude/skills/codebase-design/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/codebase-design/DEEPENING.md` | Guidelines for safely deepening shallow modules based on their dependency categories. | [[doc/index/warhammerscraper-claude-skills-codebase-design]] |
| `.claude/skills/codebase-design/DESIGN-IT-TWICE.md` | Instructions for using parallel sub-agents to design multiple radically different interfaces. | [[doc/index/warhammerscraper-claude-skills-codebase-design]] |
| `.claude/skills/codebase-design/SKILL.md` | The file defines a glossary and principles for designing deep modules with small interfaces and deep implementations. | [[doc/index/warhammerscraper-claude-skills-codebase-design]] |

## Section 4 — `.claude/skills/decision-mapping/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/decision-mapping/SKILL.md` | Documentation for a decision-mapping skill that turns loose ideas into sequenced investigation tickets. | [[doc/index/warhammerscraper-claude-skills-decision-mapping]] |

## Section 5 — `.claude/skills/design-an-interface/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/design-an-interface/SKILL.md` | Documentation for a skill that generates multiple interface designs using parallel sub-agents. | [[doc/index/warhammerscraper-claude-skills-design-an-interface]] |

## Section 6 — `.claude/skills/diagnosing-bugs/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/diagnosing-bugs/SKILL.md` | A discipline for hard bugs with phases for building feedback loops, reproducing, hypothesizing, and fixing. | [[doc/index/warhammerscraper-claude-skills-diagnosing-bugs]] |

## Section 7 — `.claude/skills/diagnosing-bugs/scripts/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/diagnosing-bugs/scripts/hitl-loop.template.sh` | A bash template for a human-in-the-loop script to reproduce application bugs. | [[doc/index/warhammerscraper-claude-skills-diagnosing-bugs-scripts]] |

## Section 8 — `.claude/skills/domain-modeling/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/domain-modeling/ADR-FORMAT.md` | Documentation specifying the format and rules for writing Architectural Decision Records. | [[doc/index/warhammerscraper-claude-skills-domain-modeling]] |
| `.claude/skills/domain-modeling/CONTEXT-FORMAT.md` | Documentation specifying the format and rules for writing domain context glossaries. | [[doc/index/warhammerscraper-claude-skills-domain-modeling]] |
| `.claude/skills/domain-modeling/SKILL.md` | Documentation for a skill that actively builds and sharpens a project's domain model. | [[doc/index/warhammerscraper-claude-skills-domain-modeling]] |

## Section 9 — `.claude/skills/edit-article/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/edit-article/SKILL.md` | Documentation for a skill that edits and improves articles by restructuring sections and tightening prose. | [[doc/index/warhammerscraper-claude-skills-edit-article]] |

## Section 10 — `.claude/skills/git-guardrails-claude-code/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/git-guardrails-claude-code/SKILL.md` | Documentation for a skill that sets up git hooks to block dangerous git commands. | [[doc/index/warhammerscraper-claude-skills-git-guardrails-claude-code]] |

## Section 11 — `.claude/skills/git-guardrails-claude-code/scripts/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/git-guardrails-claude-code/scripts/block-dangerous-git.sh` | A bash script that blocks dangerous git commands by matching patterns in tool input. | [[doc/index/warhammerscraper-claude-skills-git-guardrails-claude-code-scripts]] |

## Section 12 — `.claude/skills/grill-me/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/grill-me/SKILL.md` | Documentation for a skill that invokes a grilling session to sharpen a plan or design. | [[doc/index/warhammerscraper-claude-skills-grill-me]] |

## Section 13 — `.claude/skills/grill-with-docs/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/grill-with-docs/SKILL.md` | Documentation for a skill that runs a grilling session while creating architectural docs. | [[doc/index/warhammerscraper-claude-skills-grill-with-docs]] |

## Section 14 — `.claude/skills/grilling/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/grilling/SKILL.md` | Documentation for a skill that interviews the user relentlessly about a plan or design. | [[doc/index/warhammerscraper-claude-skills-grilling]] |

## Section 15 — `.claude/skills/handoff/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/handoff/SKILL.md` | Documentation for a skill that compacts a conversation into a handoff document for another agent. | [[doc/index/warhammerscraper-claude-skills-handoff]] |

## Section 16 — `.claude/skills/implement/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/implement/SKILL.md` | Documentation for a skill that implements work based on a PRD or set of issues. | [[doc/index/warhammerscraper-claude-skills-implement]] |

## Section 17 — `.claude/skills/improve-codebase-architecture/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/improve-codebase-architecture/HTML-REPORT.md` | The file describes an HTML report format for architectural reviews using Tailwind and Mermaid. | [[doc/index/warhammerscraper-claude-skills-improve-codebase-architecture]] |
| `.claude/skills/improve-codebase-architecture/SKILL.md` | Documentation for a skill that scans codebases for deepening opportunities and presents an HTML report. | [[doc/index/warhammerscraper-claude-skills-improve-codebase-architecture]] |

## Section 18 — `.claude/skills/migrate-to-shoehorn/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/migrate-to-shoehorn/SKILL.md` | Documentation for a skill that migrates test files from type assertions to a shoehorn library. | [[doc/index/warhammerscraper-claude-skills-migrate-to-shoehorn]] |

## Section 19 — `.claude/skills/obsidian-vault/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/obsidian-vault/SKILL.md` | Documentation for a skill that searches, creates, and manages notes in an Obsidian vault. | [[doc/index/warhammerscraper-claude-skills-obsidian-vault]] |

## Section 20 — `.claude/skills/prototype/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/prototype/LOGIC.md` | Documentation for building a terminal app prototype to test business logic and state transitions. | [[doc/index/warhammerscraper-claude-skills-prototype]] |
| `.claude/skills/prototype/SKILL.md` | Documentation for a skill that builds throwaway prototypes to answer design questions. | [[doc/index/warhammerscraper-claude-skills-prototype]] |
| `.claude/skills/prototype/UI.md` | A guide to generating multiple UI variants on a route with a floating switcher for comparison. | [[doc/index/warhammerscraper-claude-skills-prototype]] |

## Section 21 — `.claude/skills/qa/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/qa/SKILL.md` | Documentation for an interactive QA session skill that files GitHub issues based on user reports. | [[doc/index/warhammerscraper-claude-skills-qa]] |

## Section 22 — `.claude/skills/request-refactor-plan/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/request-refactor-plan/SKILL.md` | Documentation for a skill that creates detailed refactor plans via user interview and files them as issues. | [[doc/index/warhammerscraper-claude-skills-request-refactor-plan]] |

## Section 23 — `.claude/skills/resolving-merge-conflicts/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/resolving-merge-conflicts/SKILL.md` | Documentation for a skill that resolves in-progress git merge or rebase conflicts. | [[doc/index/warhammerscraper-claude-skills-resolving-merge-conflicts]] |

## Section 24 — `.claude/skills/review/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/review/SKILL.md` | Documentation for a skill that reviews code changes against standards and specifications using parallel agents. | [[doc/index/warhammerscraper-claude-skills-review]] |

## Section 25 — `.claude/skills/scaffold-exercises/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/scaffold-exercises/SKILL.md` | Documentation for a skill that creates exercise directory structures with sections, problems, and solutions. | [[doc/index/warhammerscraper-claude-skills-scaffold-exercises]] |

## Section 26 — `.claude/skills/setup-matt-pocock-skills/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/setup-matt-pocock-skills/issue-tracker-github.md` | Documentation for setting up GitHub as the issue tracker for the engineering skills. | [[doc/index/warhammerscraper-claude-skills-setup-matt-pocock-skills]] |
| `.claude/skills/setup-matt-pocock-skills/issue-tracker-gitlab.md` | Documentation for setting up GitLab as the issue tracker for the engineering skills. | [[doc/index/warhammerscraper-claude-skills-setup-matt-pocock-skills]] |
| `.claude/skills/setup-matt-pocock-skills/issue-tracker-local.md` | Documentation for setting up local markdown files as the issue tracker for the engineering skills. | [[doc/index/warhammerscraper-claude-skills-setup-matt-pocock-skills]] |
| `.claude/skills/setup-matt-pocock-skills/SKILL.md` | It describes configuring an issue tracker, triage labels, and domain docs for Matt Pocock's engineering skills. | [[doc/index/warhammerscraper-claude-skills-setup-matt-pocock-skills]] |
| `.claude/skills/setup-matt-pocock-skills/domain.md` | Documentation for how engineering skills should consume a repo's domain documentation. | [[doc/index/warhammerscraper-claude-skills-setup-matt-pocock-skills]] |
| `.claude/skills/setup-matt-pocock-skills/triage-labels.md` | Documentation mapping canonical triage roles to actual label strings used in an issue tracker. | [[doc/index/warhammerscraper-claude-skills-setup-matt-pocock-skills]] |

## Section 27 — `.claude/skills/setup-pre-commit/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/setup-pre-commit/SKILL.md` | Documentation for setting up Husky pre-commit hooks with lint-staged and Prettier. | [[doc/index/warhammerscraper-claude-skills-setup-pre-commit]] |

## Section 28 — `.claude/skills/tdd/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/tdd/SKILL.md` | Documentation for a test-driven development skill using vertical slices and tracer bullets. | [[doc/index/warhammerscraper-claude-skills-tdd]] |
| `.claude/skills/tdd/mocking.md` | Documentation outlining when and how to mock dependencies in test-driven development. | [[doc/index/warhammerscraper-claude-skills-tdd]] |
| `.claude/skills/tdd/refactoring.md` | Documentation listing common refactor candidates to look for after a TDD cycle. | [[doc/index/warhammerscraper-claude-skills-tdd]] |
| `.claude/skills/tdd/tests.md` | Documentation providing examples of good integration-style tests versus bad implementation-detail tests. | [[doc/index/warhammerscraper-claude-skills-tdd]] |

## Section 29 — `.claude/skills/teach/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/teach/GLOSSARY-FORMAT.md` | Documentation specifying the format and rules for writing a teaching workspace glossary. | [[doc/index/warhammerscraper-claude-skills-teach]] |
| `.claude/skills/teach/LEARNING-RECORD-FORMAT.md` | Documentation specifying the format and rules for writing learning records in a teaching workspace. | [[doc/index/warhammerscraper-claude-skills-teach]] |
| `.claude/skills/teach/MISSION-FORMAT.md` | Documentation specifying the format and rules for writing a teaching workspace mission statement. | [[doc/index/warhammerscraper-claude-skills-teach]] |
| `.claude/skills/teach/RESOURCES-FORMAT.md` | Documentation specifying the format and rules for curating trusted resources in a teaching workspace. | [[doc/index/warhammerscraper-claude-skills-teach]] |
| `.claude/skills/teach/SKILL.md` | A teaching skill that structures learning through HTML lessons, reference materials, and learning records. | [[doc/index/warhammerscraper-claude-skills-teach]] |

## Section 30 — `.claude/skills/to-issues/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/to-issues/SKILL.md` | Documentation for a skill that breaks a plan into independently-grabbable issues using vertical slices. | [[doc/index/warhammerscraper-claude-skills-to-issues]] |

## Section 31 — `.claude/skills/to-prd/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/to-prd/SKILL.md` | Documentation for a skill that turns conversation context into a PRD and publishes it to the issue tracker. | [[doc/index/warhammerscraper-claude-skills-to-prd]] |

## Section 32 — `.claude/skills/triage/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/triage/AGENT-BRIEF.md` | The file defines principles and a template for writing agent briefs that specify what an agent should do on GitHub issues or pull requests. | [[doc/index/warhammerscraper-claude-skills-triage]] |
| `.claude/skills/triage/OUT-OF-SCOPE.md` | Documentation for an out-of-scope knowledge base that stores persistent records of rejected feature requests. | [[doc/index/warhammerscraper-claude-skills-triage]] |
| `.claude/skills/triage/SKILL.md` | The file defines a triage skill with roles, states, and a workflow for processing issues and PRs. | [[doc/index/warhammerscraper-claude-skills-triage]] |

## Section 33 — `.claude/skills/ubiquitous-language/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/ubiquitous-language/SKILL.md` | Documentation for a skill that extracts a DDD-style ubiquitous language glossary from a conversation. | [[doc/index/warhammerscraper-claude-skills-ubiquitous-language]] |

## Section 34 — `.claude/skills/writing-beats/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/writing-beats/SKILL.md` | Documentation for a skill that shapes an article as a journey of beats with user-chosen pivots. | [[doc/index/warhammerscraper-claude-skills-writing-beats]] |

## Section 35 — `.claude/skills/writing-fragments/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/writing-fragments/SKILL.md` | Documentation for a skill that mines a user for writing fragments and appends them to a document. | [[doc/index/warhammerscraper-claude-skills-writing-fragments]] |

## Section 36 — `.claude/skills/writing-great-skills/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/writing-great-skills/GLOSSARY.md` | A glossary defining terms for the writing-great-skills guide, explaining how to wrangle determinism from stochastic systems. | [[doc/index/warhammerscraper-claude-skills-writing-great-skills]] |
| `.claude/skills/writing-great-skills/SKILL.md` | The file defines principles for writing skills, covering invocation, descriptions, information hierarchy, splitting, and pruning. | [[doc/index/warhammerscraper-claude-skills-writing-great-skills]] |

## Section 37 — `.claude/skills/writing-shape/`

| File | What it is for | Context |
|---|---|---|
| `.claude/skills/writing-shape/SKILL.md` | A skill definition for conversational article shaping from raw markdown, with a loop and format-argument guidelines. | [[doc/index/warhammerscraper-claude-skills-writing-shape]] |

## Section 38 — `docs/agents/`

| File | What it is for | Context |
|---|---|---|
| `docs/agents/domain.md` | Instructions for engineering skills to read a knowledge graph, context maps, and ADRs before exploring the codebase. | [[doc/index/warhammerscraper-docs-agents]] |
| `docs/agents/issue-tracker.md` | Conventions for using the gh CLI to create, view, list, comment on, label, and close GitHub issues and pull requests. | [[doc/index/warhammerscraper-docs-agents]] |
| `docs/agents/triage-labels.md` | A table mapping five canonical triage role labels to the corresponding label strings used in the repository's issue tracker. | [[doc/index/warhammerscraper-docs-agents]] |

## Section 39 — `docs/architecture-reviews/`

| File | What it is for | Context |
|---|---|---|
| `docs/architecture-reviews/architecture-review-20260618-143350.html` | The file contains an HTML architecture review of WarhammerScraper dated 2026-06-18 with diagrams and candidate descriptions. | [[doc/index/warhammerscraper-docs-architecture-reviews]] |

## Section 40 — `factions/`

| File | What it is for | Context |
|---|---|---|
| `factions/aos_chaos.py` | The file defines a Python dictionary mapping Chaos factions to product lists with names, prices, IDs, and image filenames. | [[doc/index/warhammerscraper-factions]] |
| `factions/aos_death.py` | The file defines two Age of Sigmar Death factions with product lists containing names, prices, SKUs, and image filenames. | [[doc/index/warhammerscraper-factions]] |
| `factions/aos_destruction.py` | The file defines a Python dictionary mapping Age of Sigmar Destruction factions to their product listings with prices and image filenames. | [[doc/index/warhammerscraper-factions]] |
| `factions/aos_order.py` | The file defines a Python dictionary mapping Age of Sigmar factions to product lists with titles, prices, slugs, and image filenames. | [[doc/index/warhammerscraper-factions]] |
| `factions/__init__.py` | A Python module importing faction data from submodules and merging them into FACTIONS_AOS, FACTIONS_40K, FACTIONS_HH, and FACTIONS. | [[doc/index/warhammerscraper-factions]] |
| `factions/horus_heresy.py` | It lists thirty-eight Horus Heresy vehicles with names, prices, product IDs, and image filenames. | [[doc/index/warhammerscraper-factions]] |
| `factions/wh40k.py` | The file defines a Python dictionary mapping Warhammer 40,000 factions to product lists with names, prices, slugs, and image filenames. | [[doc/index/warhammerscraper-factions]] |

## Section 41 — `scripts/`

| File | What it is for | Context |
|---|---|---|
| `scripts/extract_products.js` | A Chrome DevTools script that extracts product names, prices, shop slugs, and image filenames from Warhammer product cards. | [[doc/index/warhammerscraper-scripts]] |

## Section 42 — folders of binary or data files

| File | What it is for | Context |
|---|---|---|
| `data/Horus Heresy/Vehicles/` | 1 binary or data file(s) | [[doc/index/warhammerscraper]] |
| `data/WH 40k/Chaos/` | 1 binary or data file(s) | [[doc/index/warhammerscraper]] |
| `data/WH 40k/Space Marines/` | 1 binary or data file(s) | [[doc/index/warhammerscraper]] |
| `data/WH 40k/Xenos/` | 1 binary or data file(s) | [[doc/index/warhammerscraper]] |
| `data/WH Sigmar/Chaos/` | 7 binary or data file(s) | [[doc/index/warhammerscraper]] |
| `data/WH Sigmar/Death/` | 4 binary or data file(s) | [[doc/index/warhammerscraper]] |
| `data/WH Sigmar/Destruction/` | 4 binary or data file(s) | [[doc/index/warhammerscraper]] |
| `data/WH Sigmar/Order/` | 9 binary or data file(s) | [[doc/index/warhammerscraper]] |
