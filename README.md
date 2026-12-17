# Awesome D&D [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of open tools, rules data, AI game masters, agent frameworks, and datasets for running Dungeons & Dragons
5th edition (2024 rules, SRD 5.2.1) with AI agents. Every entry lists its licence. Updated 2026-12-16.


## Contents

- [Rules text (SRD)](#rules-text-srd)
- [Rules data and APIs](#rules-data-and-apis)
- [Rules engines](#rules-engines)
- [AI dungeon masters and agent frameworks](#ai-dungeon-masters-and-agent-frameworks)
- [Agent skills and prompt packs](#agent-skills-and-prompt-packs)
- [MCP servers](#mcp-servers)
- [Memory and narrative engines](#memory-and-narrative-engines)
- [Datasets and benchmarks](#datasets-and-benchmarks)
- [Table and prep tools](#table-and-prep-tools)
- [Other open game systems](#other-open-game-systems)
- [Training corpus](#training-corpus)

## Rules text (SRD)

- [dnd-5e-srd-markdown](https://github.com/downfallx/dnd-5e-srd-markdown) - SRD 5.2.1 (2024 rules) as Markdown. CC-BY-4.0 content.
- [5e-srd-markdown](https://github.com/your5e/5e-srd-markdown) - SRD 5.1 and 5.2.1 as Markdown and an Obsidian vault. CC-BY-4.0.
- [dnd-system-reference-document-5.1](https://github.com/knghtbrd/dnd-system-reference-document-5.1) - SRD 5.1 (2014 rules) as Markdown. CC-BY-4.0.

## Rules data and APIs

- [srd-5.2.1](https://github.com/adkinn/srd-5.2.1) - SRD 5.2.1 as structured JSON, with an MCP server. CC-BY-4.0.
- [5e-database](https://github.com/5e-bits/5e-database) - SRD 5.1 and 5.2 as JSON. MIT code, CC-BY-4.0/OGL data.
- [5e-database-sqlite](https://github.com/vkama/5e-database-sqlite) - The same data as SQLite. MIT code.
- [Open5e API](https://api.open5e.com/v2/documents/) - SRD plus open third-party content; licence per document. Site source: [open5e](https://github.com/open5e/open5e), modified MIT (excludes art and third-party SRD content).
- [D&D 5e API](https://www.dnd5eapi.co/) - REST API over the SRD. MIT API.
- [dnd5e (Foundry VTT)](https://github.com/foundryvtt/dnd5e) - SRD 5.2 content in Foundry format. MIT.
- [D-D-2024-spells-data](https://github.com/arshk-dm/D-D-2024-spells-data) - 2024 spells as CSV. MIT.
- [dnd2024-character-json](https://github.com/TheBigS/dnd2024-character-json) - 2024 character sheet JSON schema. Apache-2.0.

## Rules engines

- [nat20](https://github.com/tapestria/nat20) - Pure-Python, deterministic SRD 5.2 combat engine with a typed 2024 dataset: opportunity attacks, concentration, cover, AoE, weapon mastery, legendary actions, reactions, death saves, classes 1-20. MIT code, CC-BY data. **Best open combat engine found.**
- [dndwright](https://github.com/sligara7/dndwright) - Pure-Python SRD 5.2.1 rules: conditions, lookup tables, weapons, spells, creatures. MIT.
- [dungeon-master-ai](https://github.com/kiselyovd/dungeon-master-ai) - Server-authoritative combat in Rust: action economy, reach, cover, turn state machine. MIT.
- [dnd-5e-core](https://github.com/codingame-team/dnd-5e-core) - Python combat, multiattack, conditions (older SRD). MIT.
- [Arbiter-Arena](https://github.com/Nitrix119/Arbiter-Arena) - Data-driven combat simulator for testing AI agents. Apache-2.0.
- [d20](https://github.com/avrae/d20) - Fast dice engine: full roll grammar, keep/drop, rerolls, exploding dice, roll trees. MIT.

## AI dungeon masters and agent frameworks

- [open-game-master](https://github.com/Lebbitheplow/open-game-master) - Local 5e app with a CLI agent as DM; a 443-line rules-coverage checklist and an "engine boundary" that checks narration against tool results. MIT.
- [dnd-dungeon-master-assistant](https://github.com/ykamoji/dnd-dungeon-master-assistant) - Intent classifier routes each turn to a specialist agent; pass/fail judge with one actionable fix. MIT.
- [dungeon-master-assistant](https://github.com/dorian-akhs/dungeon-master-assistant) - Markdown DM skill: continuity checker, session planner, debriefer, world-builder, with campaign evals. MIT.
- [ai-dungeon-master (ITMO)](https://github.com/ITMO-Agentic-AI/ai-dungeon-master) - Eight agents on one shared game state (LangGraph). No licence stated.
- [ai-dungeon-master (eduardom4020)](https://github.com/eduardom4020/ai-dungeon-master) - Scripted scenes that test models against player overreach. No licence stated.
- [dnd-agent](https://github.com/DoubtedSteam/dnd-agent) - Agent DM in Python. MIT.
- [dungeon-master](https://github.com/Jikodis/dungeon-master) - "Agentic OS for DMs": Markdown plus Claude skills. MIT.
- [open-tabletop-gm](https://github.com/Bobby-Gray/open-tabletop-gm) - LLM-agnostic GM framework. Custom licence: read before reuse.
- [AiChatTrpg](https://github.com/Leehow/AiChatTrpg) - GM from a rules PDF plus a module. Apache-2.0.
- [halxp-voice-gamemaster](https://github.com/HAL-XP/halxp-voice-gamemaster) - Voiced Claude GM for home tables: speaks every NPC, tactical map on a TV, phones as sheets and dice, local speech recognition. SRD 5.2.1. AGPL-3.0 code; bundled adventures and media CC-BY-NC-SA.
- [diceframe](https://github.com/diceframe/diceframe) - Self-hosted AI tabletop platform: several rule systems, web UI, multiplayer, lorebook, dice checks, state tracking, chat bot. AGPL-3.0.
- [codex-questforge](https://github.com/adrianmelic/codex-questforge) - Codex-driven RPG runner with persistent 5e-compatible campaigns, dice, visuals and ambience. MIT.
- [Project_Infinity](https://github.com/electronistu/Project_Infinity) - Browser 5e-compatible RPG: the engine rolls real dice and keeps the stats, the AI DM narrates; per-turn illustrations, initiative bar. MIT code, SRD licence file.
- [dnd-llm-game](https://github.com/tegridydev/dnd-llm-game) - Solo party game where code owns dice, combat, resources and progression and the model only narrates; any local or hosted OpenAI-compatible model. Permissive custom licence (IDCDW).

## Agent skills and prompt packs

- [dnd-agents (c4da)](https://github.com/c4da/dnd-agents) - Prompt skills: classic DM, a party of agents, quests. MIT.
- [claude-dnd-skill](https://github.com/neuralinitiative/claude-dnd-skill) - Claude DM skill on SRD 5.1 (2014 rules). AGPL-3.0.

## MCP servers

- [mnehmos.rpg.mcp](https://github.com/Mnehmos/mnehmos.rpg.mcp) - Rules-enforced 5e backend as 28 MCP tools. MIT.
- [dndkit](https://pypi.org/project/dndkit/) - MCP campaign and dice server for voice GMs. MIT.
- [dnd-mcp (procload)](https://github.com/procload/dnd-mcp) - The D&D 5e API as MCP resources, tools and prompts. MIT.
- [dnd-mcp](https://github.com/heffrey78/dnd-mcp), [5eMCP](https://github.com/jazzsequence/5eMCP), [gamemaster-mcp](https://github.com/study-flamingo/gamemaster-mcp) - Rules lookup MCPs (2024 default). No licence stated.

## Memory and narrative engines

- [talemate](https://github.com/vegu-ai/talemate) - Per-agent model choice, world-state agent, summariser. AGPL-3.0.
- [Open-Theatre](https://github.com/johnnie193/Open-Theatre) - Director and actor agents with hierarchical memory. No licence stated.
- [drama-engine](https://github.com/Write-with-LAIKA/drama-engine) - Narrative agent framework (TypeScript). MIT.
- [ReMe](https://github.com/agentscope-ai/ReMe) - Long-term memory for agents.

## Datasets and benchmarks

- [FIREBALL](https://huggingface.co/datasets/lara-martin/FIREBALL) - 153,829 turns of real D&D play with Avrae game state. CC-BY-4.0.
- [RPGBench](https://arxiv.org/abs/2502.00595) - Rule checks plus an LLM judge, with a human-agreement study.
- [tale-suite](https://github.com/microsoft/tale-suite) - Text-adventure benchmark with ReAct and reasoning agents. MIT.
- [CriticaLLM](https://arxiv.org/pdf/2610.21525) - Autonomous GM split into story, exploration and combat phases, with an LLM judge.

## Table and prep tools

- [avrae](https://github.com/avrae/avrae) - Discord bot for running 5e: dice, initiative, character sheets, aliases. GPL-3.0.
- [dungeon-master-tool](https://github.com/elymsyr/dungeon-master-tool) - Cross-platform DM app: world building on your own rules, second screen, battle map, online play. CC-BY-NC-4.0.
- [COMPASS](https://github.com/DSPaul/COMPASS) - Resource manager for TTRPG books, maps and files. AGPL-3.0.
- [Eigengrau's Essential Establishment Generator](https://github.com/ryceg/Eigengrau-s-Essential-Establishment-Generator) - Town generator with buildings, NPCs and relationships, for any fantasy setting. MIT.
- [dndGenerator](https://github.com/Cellule/dndGenerator) - NPC generator. MIT.
- [DND-5e-LaTeX-Template](https://github.com/rpgtex/DND-5e-LaTeX-Template) - LaTeX package that typesets material in the 5e book style. MIT.

## Other open game systems

- [Level Up A5E SRD](https://a5esrd.com/a5esrd) - CC-BY-4.0 / ORC.
- [Black Flag Reference Document](https://bfrd.net/) - ORC / CC-BY-4.0.
- [Basic Fantasy RPG](https://www.basicfantasy.org/) - CC-BY-SA-4.0.
- [Cairn](https://cairnrpg.com/) - CC-BY-SA-4.0.
- [Dungeon World SRD](https://www.dungeonworldsrd.com/) - CC-BY-3.0.
- [Ironsworn](https://www.ironswornrpg.com/) - CC-BY-4.0.
- [Old-School Essentials SRD](https://ose.srd.wiki/), [13th Age SRD](https://archive.org/details/13thAgeSystemReferenceDocument), [Swords & Wizardry](https://www.swordsandwizardry.com/), [Labyrinth Lord](https://goblinoidgames.com/) - OGL 1.0a.

## Training corpus

`corpus/manifest.jsonl` lists the machine-readable sources above with licence and tier; `scripts/fetch_corpus.py` clones or
downloads them into `corpus/raw/` (gitignored). Tier 1 = CC-BY / CC-BY-SA / ORC, fine for training with attribution;
tier 2 = OGL 1.0a, Open Game Content only.

## Licence

The list is CC0 1.0 ([LICENSE](LICENSE)). Linked works keep their own licences. Dungeons & Dragons and D&D are trademarks of
Wizards of the Coast LLC; this is an unofficial fan project, not affiliated with or endorsed by Wizards of the Coast.
