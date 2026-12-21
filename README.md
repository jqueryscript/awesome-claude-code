<div align="center">

# Awesome Claude Code

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Curated list of tools, skills, plugins, and MCP servers for agentic coding tools — [Claude Code](https://github.com/anthropics/claude-code), [Codex](https://github.com/openai/codex), [Gemini CLI](https://github.com/google-gemini/gemini-cli), [Cursor](https://www.cursor.com/), and more.

Only repositories with **1,000+ stars** are listed. PRs are always welcome!

</div>

## Contents

- [Official](#official)
- [Configuration & Rules](#configuration--rules)
- [Skills & Plugins](#skills--plugins)
- [Agent Orchestration](#agent-orchestration)
- [GUI & IDE](#gui--ide)
- [Monitoring & Analytics](#monitoring--analytics)
- [Learning & Reference](#learning--reference)
- [Proxy & Customization](#proxy--customization)
- [MCP Ecosystem](#mcp-ecosystem)
  - [Core & Frameworks](#core--frameworks)
  - [Servers](#servers)

---

## Official

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | ![](https://img.shields.io/github/stars/anthropics/claude-code?style=flat-square&logo=github) | Agentic coding CLI for terminals and IDEs with codebase understanding and git workflows |
| [anthropics/skills](https://github.com/anthropics/skills) | ![](https://img.shields.io/github/stars/anthropics/skills?style=flat-square&logo=github) | Dynamic instruction folders that teach Claude specialized tasks like doc creation and data analysis |
| [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) | ![](https://img.shields.io/github/stars/anthropics/claude-code-action?style=flat-square&logo=github) | GitHub Action for PR reviews, code changes, and issue triage via @claude mentions |
| [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) | ![](https://img.shields.io/github/stars/anthropics/claude-code-security-review?style=flat-square&logo=github) | GitHub Action that detects security vulnerabilities in PR diffs using semantic analysis |
| [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) | ![](https://img.shields.io/github/stars/anthropics/claude-agent-sdk-python?style=flat-square&logo=github) | Python SDK to build autonomous agents with file editing, command execution, and tool use |
| [anthropics/claude-agent-sdk-typescript](https://github.com/anthropics/claude-agent-sdk-typescript) | ![](https://img.shields.io/github/stars/anthropics/claude-agent-sdk-typescript?style=flat-square&logo=github) | TypeScript SDK to build autonomous agents with Claude Code's agentic capabilities |
| [anthropics/anthropic-sdk-python](https://github.com/anthropics/anthropic-sdk-python) | ![](https://img.shields.io/github/stars/anthropics/anthropic-sdk-python?style=flat-square&logo=github) | Typed Python client for the Claude REST API with sync and async support |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | ![](https://img.shields.io/github/stars/anthropics/claude-plugins-official?style=flat-square&logo=github) | Official Anthropic-managed directory of Claude Code Plugins |
| [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) | ![](https://img.shields.io/github/stars/anthropics/claude-cookbooks?style=flat-square&logo=github) | Copy-paste notebooks for RAG, tool use, vision, classification, and Claude integrations |
| [anthropics/claude-agent-sdk-demos](https://github.com/anthropics/claude-agent-sdk-demos) | ![](https://img.shields.io/github/stars/anthropics/claude-agent-sdk-demos?style=flat-square&logo=github) | Official Claude Agent SDK demos and examples |

## Configuration & Rules

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) | ![](https://img.shields.io/github/stars/gsd-build/get-shit-done?style=flat-square&logo=github) | Context engineering and spec-driven dev system for Claude Code and OpenCode |
| [coleam00/context-engineering-intro](https://github.com/coleam00/context-engineering-intro) | ![](https://img.shields.io/github/stars/coleam00/context-engineering-intro?style=flat-square&logo=github) | Context engineering guide centered on Claude Code |
| [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | ![](https://img.shields.io/github/stars/affaan-m/everything-claude-code?style=flat-square&logo=github) | Battle-tested Claude Code configs: agents, skills, hooks, commands, rules, and MCPs |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | ![](https://img.shields.io/github/stars/hesreallyhim/awesome-claude-code?style=flat-square&logo=github) | Curated list of skills, hooks, slash-commands, tools, and plugins for Claude Code |
| [SuperClaude-Org/SuperClaude_Framework](https://github.com/SuperClaude-Org/SuperClaude_Framework) | ![](https://img.shields.io/github/stars/SuperClaude-Org/SuperClaude_Framework?style=flat-square&logo=github) | 30 slash commands, 16 agents, and 7 behavioral modes for Claude Code development |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | ![](https://img.shields.io/github/stars/davila7/claude-code-templates?style=flat-square&logo=github) | CLI + web catalog to browse and install 100+ agents, commands, hooks, and MCPs |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | ![](https://img.shields.io/github/stars/Yeachan-Heo/oh-my-claudecode?style=flat-square&logo=github) | Multi-agent orchestration with 5 execution modes and automatic parallelization |
| [steipete/agent-rules](https://github.com/steipete/agent-rules) | ![](https://img.shields.io/github/stars/steipete/agent-rules?style=flat-square&logo=github) | Shared guardrail rules and helper scripts for Claude Code and Cursor agents |
| [diet103/claude-code-infrastructure-showcase](https://github.com/diet103/claude-code-infrastructure-showcase) | ![](https://img.shields.io/github/stars/diet103/claude-code-infrastructure-showcase?style=flat-square&logo=github) | Reference library for auto-activating skills, modular skill patterns, and hook systems |
| [ChrisWiles/claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase) | ![](https://img.shields.io/github/stars/ChrisWiles/claude-code-showcase?style=flat-square&logo=github) | Full project config example with skill auto-activation, CI workflows, and JIRA integration |
| [OneRedOak/claude-code-workflows](https://github.com/OneRedOak/claude-code-workflows) | ![](https://img.shields.io/github/stars/OneRedOak/claude-code-workflows?style=flat-square&logo=github) | Battle-tested workflows from an AI-native startup |
| [centminmod/my-claude-code-setup](https://github.com/centminmod/my-claude-code-setup) | ![](https://img.shields.io/github/stars/centminmod/my-claude-code-setup?style=flat-square&logo=github) | CLAUDE.md config template with memory bank system |
| [github/spec-kit](https://github.com/github/spec-kit) | ![](https://img.shields.io/github/stars/github/spec-kit?style=flat-square&logo=github) | GitHub's official toolkit for Spec-Driven Development |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | ![](https://img.shields.io/github/stars/Fission-AI/OpenSpec?style=flat-square&logo=github) | Spec-driven development for AI coding assistants |
| [agentsmd/agents.md](https://github.com/agentsmd/agents.md) | ![](https://img.shields.io/github/stars/agentsmd/agents.md?style=flat-square&logo=github) | AGENTS.md — simple, open format for guiding coding agents |
| [MrLesk/Backlog.md](https://github.com/MrLesk/Backlog.md) | ![](https://img.shields.io/github/stars/MrLesk/Backlog.md?style=flat-square&logo=github) | Human-AI agent project collaboration management in a git ecosystem |
| [buildermethods/agent-os](https://github.com/buildermethods/agent-os) | ![](https://img.shields.io/github/stars/buildermethods/agent-os?style=flat-square&logo=github) | Inject codebase standards and write better specs for spec-driven development |
| [Pimzino/claude-code-spec-workflow](https://github.com/Pimzino/claude-code-spec-workflow) | ![](https://img.shields.io/github/stars/Pimzino/claude-code-spec-workflow?style=flat-square&logo=github) | Automated spec-driven workflows for Claude Code (requirements → design → tasks → implementation) |
| [sanjeed5/awesome-cursor-rules-mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc) | ![](https://img.shields.io/github/stars/sanjeed5/awesome-cursor-rules-mdc?style=flat-square&logo=github) | Curated list of awesome Cursor Rules .mdc files |
| [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) | ![](https://img.shields.io/github/stars/gemini-cli-extensions/conductor?style=flat-square&logo=github) | Gemini CLI extension for specifying, planning, and implementing software features |
| [gotalab/cc-sdd](https://github.com/gotalab/cc-sdd) | ![](https://img.shields.io/github/stars/gotalab/cc-sdd?style=flat-square&logo=github) | Spec-driven dev commands for Claude Code, Codex, Cursor, Gemini CLI, and more |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | ![](https://img.shields.io/github/stars/shanraisshan/claude-code-best-practice?style=flat-square&logo=github) | Claude Code best practices collection |
| [intellectronica/ruler](https://github.com/intellectronica/ruler) | ![](https://img.shields.io/github/stars/intellectronica/ruler?style=flat-square&logo=github) | Apply the same rules to all coding agents |
| [Wirasm/PRPs-agentic-eng](https://github.com/Wirasm/PRPs-agentic-eng) | ![](https://img.shields.io/github/stars/Wirasm/PRPs-agentic-eng?style=flat-square&logo=github) | Prompts and workflows for agentic engineering |
| [peterkrueck/Claude-Code-Development-Kit](https://github.com/peterkrueck/Claude-Code-Development-Kit) | ![](https://img.shields.io/github/stars/peterkrueck/Claude-Code-Development-Kit?style=flat-square&logo=github) | Custom Claude Code workflow with hooks, MCP, and sub agents for context at scale |
| [catlog22/Claude-Code-Workflow](https://github.com/catlog22/Claude-Code-Workflow) | ![](https://img.shields.io/github/stars/catlog22/Claude-Code-Workflow?style=flat-square&logo=github) | JSON-driven multi-agent dev framework with CLI orchestration (Gemini/Qwen/Codex) |
| [CloudAI-X/claude-workflow-v2](https://github.com/CloudAI-X/claude-workflow-v2) | ![](https://img.shields.io/github/stars/CloudAI-X/claude-workflow-v2?style=flat-square&logo=github) | Universal Claude Code workflow plugin with agents, skills, hooks, and commands |
| [feiskyer/claude-code-settings](https://github.com/feiskyer/claude-code-settings) | ![](https://img.shields.io/github/stars/feiskyer/claude-code-settings?style=flat-square&logo=github) | Claude Code settings, commands, and agents for vibe coding |
| [gadievron/raptor](https://github.com/gadievron/raptor) | ![](https://img.shields.io/github/stars/gadievron/raptor?style=flat-square&logo=github) | Turn Claude Code into an offensive/defensive security agent with rules and sub-agents |
| [Dicklesworthstone/agentic_coding_flywheel_setup](https://github.com/Dicklesworthstone/agentic_coding_flywheel_setup) | ![](https://img.shields.io/github/stars/Dicklesworthstone/agentic_coding_flywheel_setup?style=flat-square&logo=github) | Bootstrap Ubuntu VPS into multi-agent dev environment for Claude Code, Codex, and Gemini CLI |
| [m0n0x41d/quint-code](https://github.com/m0n0x41d/quint-code) | ![](https://img.shields.io/github/stars/m0n0x41d/quint-code?style=flat-square&logo=github) | Structured reasoning framework for Claude Code, Gemini CLI, Cursor, and Codex |
| [garrytan/gstack](https://github.com/garrytan/gstack) | ![](https://img.shields.io/github/stars/garrytan/gstack?style=flat-square&logo=github) | Garry Tan's Claude Code setup with 15 opinionated role-based tools |
| [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) | ![](https://img.shields.io/github/stars/forrestchang/andrej-karpathy-skills?style=flat-square&logo=github) | CLAUDE.md derived from Karpathy's observations on common LLM coding pitfalls |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | ![](https://img.shields.io/github/stars/VoltAgent/awesome-design-md?style=flat-square&logo=github) | DESIGN.md collection inspired by major brand design systems for agent UI scaffolding |
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | ![](https://img.shields.io/github/stars/PatrickJS/awesome-cursorrules?style=flat-square&logo=github) | The de-facto curated list of Cursor rules and configs |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | ![](https://img.shields.io/github/stars/github/awesome-copilot?style=flat-square&logo=github) | GitHub's community-curated Copilot instructions, agents, skills, and configs |
| [google-labs-code/design.md](https://github.com/google-labs-code/design.md) | ![](https://img.shields.io/github/stars/google-labs-code/design.md?style=flat-square&logo=github) | Google's open spec for describing visual identity to coding agents (DESIGN.md) |
| [drona23/claude-token-efficient](https://github.com/drona23/claude-token-efficient) | ![](https://img.shields.io/github/stars/drona23/claude-token-efficient?style=flat-square&logo=github) | Drop-in CLAUDE.md that keeps Claude responses terse for heavy workflows |

## Skills & Plugins

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) | ![](https://img.shields.io/github/stars/kepano/obsidian-skills?style=flat-square&logo=github) | Agent skills for Obsidian |
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | ![](https://img.shields.io/github/stars/muratcankoylan/Agent-Skills-for-Context-Engineering?style=flat-square&logo=github) | Context engineering skills for multi-agent architectures |
| [numman-ali/openskills](https://github.com/numman-ali/openskills) | ![](https://img.shields.io/github/stars/numman-ali/openskills?style=flat-square&logo=github) | Universal skills loader (`npm i -g openskills`) |
| [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) | ![](https://img.shields.io/github/stars/sickn33/antigravity-awesome-skills?style=flat-square&logo=github) | 700+ skills for Claude Code/Antigravity/Cursor |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | ![](https://img.shields.io/github/stars/coreyhaines31/marketingskills?style=flat-square&logo=github) | Marketing skills (CRO, copywriting, SEO, analytics) |
| [refly-ai/refly](https://github.com/refly-ai/refly) | ![](https://img.shields.io/github/stars/refly-ai/refly?style=flat-square&logo=github) | Open-source agent skills builder |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | ![](https://img.shields.io/github/stars/vercel-labs/agent-skills?style=flat-square&logo=github) | React, Next.js, and web design best-practice rules for AI coding agents |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | ![](https://img.shields.io/github/stars/vercel-labs/skills?style=flat-square&logo=github) | CLI tool to install agent skills across 35+ coding agents via `npx skills add` |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | ![](https://img.shields.io/github/stars/vercel-labs/agent-browser?style=flat-square&logo=github) | Headless browser automation CLI for AI agents with Rust backend and Playwright |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | ![](https://img.shields.io/github/stars/ComposioHQ/awesome-claude-skills?style=flat-square&logo=github) | Curated skills list + Composio plugin connecting Claude to 500+ external apps |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | ![](https://img.shields.io/github/stars/VoltAgent/awesome-agent-skills?style=flat-square&logo=github) | 200+ agent skills from official dev teams, compatible with 10+ coding agents |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | ![](https://img.shields.io/github/stars/travisvn/awesome-claude-skills?style=flat-square&logo=github) | Curated Claude Skills list with progressive-disclosure architecture explained |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | ![](https://img.shields.io/github/stars/nextlevelbuilder/ui-ux-pro-max-skill?style=flat-square&logo=github) | Design intelligence skill with 100 reasoning rules and 67 UI style presets |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ![](https://img.shields.io/github/stars/thedotmack/claude-mem?style=flat-square&logo=github) | Plugin that captures session history, compresses it with AI, and injects context |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | ![](https://img.shields.io/github/stars/OthmanAdi/planning-with-files?style=flat-square&logo=github) | Manus-style persistent markdown planning skill with session recovery |
| [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) | ![](https://img.shields.io/github/stars/EveryInc/compound-engineering-plugin?style=flat-square&logo=github) | Plan-work-review-compound loop plugin with worktrees and multi-agent review |
| [obra/superpowers](https://github.com/obra/superpowers) | ![](https://img.shields.io/github/stars/obra/superpowers?style=flat-square&logo=github) | Full dev workflow skill: spec elicitation, TDD planning, and subagent execution |
| [agentskills/agentskills](https://github.com/agentskills/agentskills) | ![](https://img.shields.io/github/stars/agentskills/agentskills?style=flat-square&logo=github) | Open spec and SDK for the Agent Skills format maintained by Anthropic |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | ![](https://img.shields.io/github/stars/supabase/agent-skills?style=flat-square&logo=github) | Postgres and Supabase best-practice skills for schema, RLS, and query tuning |
| [hesreallyhim/a-list-of-claude-code-agents](https://github.com/hesreallyhim/a-list-of-claude-code-agents) | ![](https://img.shields.io/github/stars/hesreallyhim/a-list-of-claude-code-agents?style=flat-square&logo=github) | Community-submitted collection of Claude Code sub-agent prompts and frameworks |
| [blader/humanizer](https://github.com/blader/humanizer) | ![](https://img.shields.io/github/stars/blader/humanizer?style=flat-square&logo=github) | Skill to remove AI writing traces |
| [SawyerHood/dev-browser](https://github.com/SawyerHood/dev-browser) | ![](https://img.shields.io/github/stars/SawyerHood/dev-browser?style=flat-square&logo=github) | Browser automation skill for Claude Code |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) | ![](https://img.shields.io/github/stars/jarrodwatts/claude-hud?style=flat-square&logo=github) | Plugin showing context usage, tools, agents, todos |
| [trailofbits/skills](https://github.com/trailofbits/skills) | ![](https://img.shields.io/github/stars/trailofbits/skills?style=flat-square&logo=github) | Security research skills from Trail of Bits |
| [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) | ![](https://img.shields.io/github/stars/lackeyjb/playwright-skill?style=flat-square&logo=github) | Playwright browser automation skill |
| [blader/Claudeception](https://github.com/blader/Claudeception) | ![](https://img.shields.io/github/stars/blader/Claudeception?style=flat-square&logo=github) | Autonomous skill extraction and continuous learning |
| [microsoft/skills](https://github.com/microsoft/skills) | ![](https://img.shields.io/github/stars/microsoft/skills?style=flat-square&logo=github) | Microsoft's agent skills and MCP servers |
| [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) | ![](https://img.shields.io/github/stars/BehiSecc/awesome-claude-skills?style=flat-square&logo=github) | Curated list of Claude Skills |
| [aidenybai/react-grab](https://github.com/aidenybai/react-grab) | ![](https://img.shields.io/github/stars/aidenybai/react-grab?style=flat-square&logo=github) | Select context for coding agents directly from your website |
| [campfirein/cipher](https://github.com/campfirein/cipher) | ![](https://img.shields.io/github/stars/campfirein/cipher?style=flat-square&logo=github) | Open-source memory layer for coding agents (Cursor, Codex, Claude Code, Gemini CLI) |
| [PleasePrompto/notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill) | ![](https://img.shields.io/github/stars/PleasePrompto/notebooklm-skill?style=flat-square&logo=github) | Query Google NotebookLM with source-grounded answers from Claude Code |
| [antfu/skills](https://github.com/antfu/skills) | ![](https://img.shields.io/github/stars/antfu/skills?style=flat-square&logo=github) | Anthony Fu's curated collection of agent skills |
| [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) | ![](https://img.shields.io/github/stars/Orchestra-Research/AI-Research-SKILLs?style=flat-square&logo=github) | AI research and engineering skills for Claude Code, Codex, Gemini, and more |
| [czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills) | ![](https://img.shields.io/github/stars/czlonkowski/n8n-skills?style=flat-square&logo=github) | n8n skillset for Claude Code to build flawless n8n workflows |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | ![](https://img.shields.io/github/stars/mvanhorn/last30days-skill?style=flat-square&logo=github) | Claude Code skill that researches topics across Reddit + X from the last 30 days |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | ![](https://img.shields.io/github/stars/heilcheng/awesome-agent-skills?style=flat-square&logo=github) | Curated skills, tools, tutorials, and capabilities for AI coding agents |
| [supermemoryai/claude-supermemory](https://github.com/supermemoryai/claude-supermemory) | ![](https://img.shields.io/github/stars/supermemoryai/claude-supermemory?style=flat-square&logo=github) | Enable Claude Code to learn in real-time and update its knowledge |
| [mindfold-ai/Trellis](https://github.com/mindfold-ai/Trellis) | ![](https://img.shields.io/github/stars/mindfold-ai/Trellis?style=flat-square&logo=github) | All-in-one AI framework and toolkit for Claude Code and Cursor |
| [timescale/pg-aiguide](https://github.com/timescale/pg-aiguide) | ![](https://img.shields.io/github/stars/timescale/pg-aiguide?style=flat-square&logo=github) | Postgres skills and documentation for AI coding tools |
| [snyk/agent-scan](https://github.com/snyk/agent-scan) | ![](https://img.shields.io/github/stars/snyk/agent-scan?style=flat-square&logo=github) | Security scanner for AI agents, MCP servers, and agent skills |
| [ComposioHQ/awesome-claude-plugins](https://github.com/ComposioHQ/awesome-claude-plugins) | ![](https://img.shields.io/github/stars/ComposioHQ/awesome-claude-plugins?style=flat-square&logo=github) | Curated plugins extending Claude Code with commands, agents, hooks, and MCP |
| [pchalasani/claude-code-tools](https://github.com/pchalasani/claude-code-tools) | ![](https://img.shields.io/github/stars/pchalasani/claude-code-tools?style=flat-square&logo=github) | Practical productivity tools for Claude Code, Codex, and similar CLI coding agents |
| [AvdLee/SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) | ![](https://img.shields.io/github/stars/AvdLee/SwiftUI-Agent-Skill?style=flat-square&logo=github) | SwiftUI best-practice guidance skill in Agent Skills format |
| [PeonPing/peon-ping](https://github.com/PeonPing/peon-ping) | ![](https://img.shields.io/github/stars/PeonPing/peon-ping?style=flat-square&logo=github) | Warcraft III Peon voice notifications for Claude Code and Codex |
| [kenryu42/claude-code-safety-net](https://github.com/kenryu42/claude-code-safety-net) | ![](https://img.shields.io/github/stars/kenryu42/claude-code-safety-net?style=flat-square&logo=github) | Safety net plugin catching destructive git and filesystem commands |
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | ![](https://img.shields.io/github/stars/VoltAgent/awesome-openclaw-skills?style=flat-square&logo=github) | Curated awesome-list of 3,002 OpenClaw agent skills |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) | ![](https://img.shields.io/github/stars/sirmalloc/ccstatusline?style=flat-square&logo=github) | Customizable statusline for Claude Code CLI |
| [yoanbernabeu/grepai](https://github.com/yoanbernabeu/grepai) | ![](https://img.shields.io/github/stars/yoanbernabeu/grepai?style=flat-square&logo=github) | Semantic code search CLI for AI agents (100% local) |
| [antonbabenko/terraform-skill](https://github.com/antonbabenko/terraform-skill) | ![](https://img.shields.io/github/stars/antonbabenko/terraform-skill?style=flat-square&logo=github) | Claude Agent Skill for Terraform and OpenTofu |
| [expo/skills](https://github.com/expo/skills) | ![](https://img.shields.io/github/stars/expo/skills?style=flat-square&logo=github) | Official Expo team AI agent skills |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | ![](https://img.shields.io/github/stars/op7418/Humanizer-zh?style=flat-square&logo=github) | Chinese AI-writing de-detection skill for natural-sounding text output |
| [libukai/awesome-agent-skills](https://github.com/libukai/awesome-agent-skills) | ![](https://img.shields.io/github/stars/libukai/awesome-agent-skills?style=flat-square&logo=github) | Definitive guide to Agent Skills: quick start, tutorials, and curated skills directory |
| [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) | ![](https://img.shields.io/github/stars/Jeffallan/claude-skills?style=flat-square&logo=github) | 66 specialized skills for full-stack developers using Claude Code |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | ![](https://img.shields.io/github/stars/alirezarezvani/claude-skills?style=flat-square&logo=github) | 169 production-ready skills for Claude Code, Codex, and OpenClaw |
| [brennercruvinel/CCPlugins](https://github.com/brennercruvinel/CCPlugins) | ![](https://img.shields.io/github/stars/brennercruvinel/CCPlugins?style=flat-square&logo=github) | 24 enterprise-grade Claude Code commands and plugin framework |
| [jeremylongshore/claude-code-plugins-plus-skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) | ![](https://img.shields.io/github/stars/jeremylongshore/claude-code-plugins-plus-skills?style=flat-square&logo=github) | 270+ Claude Code plugins with 739 agent skills and CCPI package manager |
| [agenticnotetaking/arscontexta](https://github.com/agenticnotetaking/arscontexta) | ![](https://img.shields.io/github/stars/agenticnotetaking/arscontexta?style=flat-square&logo=github) | Claude Code plugin generating individualized knowledge systems from conversations |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ![](https://img.shields.io/github/stars/Panniantong/Agent-Reach?style=flat-square&logo=github) | CLI to read and search Twitter, Reddit, YouTube, and GitHub for AI agents |
| [htdt/godogen](https://github.com/htdt/godogen) | ![](https://img.shields.io/github/stars/htdt/godogen?style=flat-square&logo=github) | Claude Code skills that build complete Godot 4 projects from a game description |
| [SimoneAvogadro/android-reverse-engineering-skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) | ![](https://img.shields.io/github/stars/SimoneAvogadro/android-reverse-engineering-skill?style=flat-square&logo=github) | Claude Code skill for Android app reverse engineering |
| [Ceeon/videocut-skills](https://github.com/Ceeon/videocut-skills) | ![](https://img.shields.io/github/stars/Ceeon/videocut-skills?style=flat-square&logo=github) | Video editing agent skill for Claude Code |
| [Lum1104/Understand-Anything](https://github.com/Lum1104/Understand-Anything) | ![](https://img.shields.io/github/stars/Lum1104/Understand-Anything?style=flat-square&logo=github) | Turn any codebase into an interactive knowledge graph via Claude Code skills |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | ![](https://img.shields.io/github/stars/addyosmani/agent-skills?style=flat-square&logo=github) | Production-grade engineering skills for AI coding agents from Addy Osmani |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | ![](https://img.shields.io/github/stars/K-Dense-AI/scientific-agent-skills?style=flat-square&logo=github) | Ready-to-use Agent Skills for research, science, engineering, finance, and writing |
| [nizos/tdd-guard](https://github.com/nizos/tdd-guard) | ![](https://img.shields.io/github/stars/nizos/tdd-guard?style=flat-square&logo=github) | TDD enforcement for Claude Code via hooks blocking non-test-driven edits |

## Agent Orchestration

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [steveyegge/beads](https://github.com/steveyegge/beads) | ![](https://img.shields.io/github/stars/steveyegge/beads?style=flat-square&logo=github) | Memory upgrade for coding agents |
| [humanlayer/humanlayer](https://github.com/humanlayer/humanlayer) | ![](https://img.shields.io/github/stars/humanlayer/humanlayer?style=flat-square&logo=github) | Human-in-the-loop for AI coding agents |
| [automazeio/ccpm](https://github.com/automazeio/ccpm) | ![](https://img.shields.io/github/stars/automazeio/ccpm?style=flat-square&logo=github) | Claude Code project management (GitHub Issues + worktrees) |
| [smtg-ai/claude-squad](https://github.com/smtg-ai/claude-squad) | ![](https://img.shields.io/github/stars/smtg-ai/claude-squad?style=flat-square&logo=github) | Terminal multiplexer to run and manage multiple AI coding agents in parallel |
| [ruvnet/claude-flow](https://github.com/ruvnet/claude-flow) | ![](https://img.shields.io/github/stars/ruvnet/claude-flow?style=flat-square&logo=github) | Multi-agent orchestration framework with swarm coordination and self-learning |
| [wshobson/agents](https://github.com/wshobson/agents) | ![](https://img.shields.io/github/stars/wshobson/agents?style=flat-square&logo=github) | 73 plugins with 112 specialized agents, 146 skills, and 79 dev tools for Claude Code |
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | ![](https://img.shields.io/github/stars/VoltAgent/awesome-claude-code-subagents?style=flat-square&logo=github) | Curated collection of 126+ ready-to-install specialized Claude Code subagents |
| [vercel-labs/coding-agent-template](https://github.com/vercel-labs/coding-agent-template) | ![](https://img.shields.io/github/stars/vercel-labs/coding-agent-template?style=flat-square&logo=github) | Deploy multi-agent coding tasks in Vercel Sandbox with GitHub integration |
| [coder/agentapi](https://github.com/coder/agentapi) | ![](https://img.shields.io/github/stars/coder/agentapi?style=flat-square&logo=github) | HTTP API to control Claude Code, Aider, Codex, Goose, and other coding agents |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) | ![](https://img.shields.io/github/stars/frankbria/ralph-claude-code?style=flat-square&logo=github) | Autonomous dev loop with intelligent exit detection, rate limiting, and circuit breaker |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) | ![](https://img.shields.io/github/stars/UfoMiao/zcf?style=flat-square&logo=github) | Zero-config CLI to set up Claude Code & Codex with providers, MCPs, and workflows |
| [parcadei/Continuous-Claude-v3](https://github.com/parcadei/Continuous-Claude-v3) | ![](https://img.shields.io/github/stars/parcadei/Continuous-Claude-v3?style=flat-square&logo=github) | Context management via hooks, ledgers, and handoffs |
| [kodu-ai/claude-coder](https://github.com/kodu-ai/claude-coder) | ![](https://img.shields.io/github/stars/kodu-ai/claude-coder?style=flat-square&logo=github) | Autonomous coding agent VSCode extension leveraging Claude |
| [vijaythecoder/awesome-claude-agents](https://github.com/vijaythecoder/awesome-claude-agents) | ![](https://img.shields.io/github/stars/vijaythecoder/awesome-claude-agents?style=flat-square&logo=github) | Orchestrated sub-agent dev team powered by Claude Code |
| [moazbuilds/CodeMachine-CLI](https://github.com/moazbuilds/CodeMachine-CLI) | ![](https://img.shields.io/github/stars/moazbuilds/CodeMachine-CLI?style=flat-square&logo=github) | Orchestrate AI coding agents into repeatable, long-running workflows |
| [cexll/myclaude](https://github.com/cexll/myclaude) | ![](https://img.shields.io/github/stars/cexll/myclaude?style=flat-square&logo=github) | Multi-agent orchestration workflow for Claude Code, Codex, Gemini, and OpenCode |
| [mikeyobrien/ralph-orchestrator](https://github.com/mikeyobrien/ralph-orchestrator) | ![](https://img.shields.io/github/stars/mikeyobrien/ralph-orchestrator?style=flat-square&logo=github) | Ralph Wiggum technique for autonomous AI agent orchestration |
| [google-github-actions/run-gemini-cli](https://github.com/google-github-actions/run-gemini-cli) | ![](https://img.shields.io/github/stars/google-github-actions/run-gemini-cli?style=flat-square&logo=github) | GitHub Action invoking the Gemini CLI |
| [Dicklesworthstone/mcp_agent_mail](https://github.com/Dicklesworthstone/mcp_agent_mail) | ![](https://img.shields.io/github/stars/Dicklesworthstone/mcp_agent_mail?style=flat-square&logo=github) | Async coordination layer for AI coding agents with identities, inboxes, and threads |
| [superset-sh/superset](https://github.com/superset-sh/superset) | ![](https://img.shields.io/github/stars/superset-sh/superset?style=flat-square&logo=github) | Command center for running teams of Claude Code, OpenCode, Codex, and other agents |
| [Danau5tin/multi-agent-coding-system](https://github.com/Danau5tin/multi-agent-coding-system) | ![](https://img.shields.io/github/stars/Danau5tin/multi-agent-coding-system?style=flat-square&logo=github) | Orchestrator, explorer, and coder agents with intelligent context sharing |
| [covibes/zeroshot](https://github.com/covibes/zeroshot) | ![](https://img.shields.io/github/stars/covibes/zeroshot?style=flat-square&logo=github) | Autonomous engineering team CLI supporting Claude Code, Codex, OpenCode, and Gemini CLI |
| [github/gh-aw](https://github.com/github/gh-aw) | ![](https://img.shields.io/github/stars/github/gh-aw?style=flat-square&logo=github) | GitHub official Agentic Workflows CLI extension |
| [RunMaestro/Maestro](https://github.com/RunMaestro/Maestro) | ![](https://img.shields.io/github/stars/RunMaestro/Maestro?style=flat-square&logo=github) | Agent orchestration command center for Claude Code, Codex, and OpenCode |
| [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk) | ![](https://img.shields.io/github/stars/max-sixty/worktrunk?style=flat-square&logo=github) | Git worktree CLI for parallel AI agent workflows |
| [superagent-ai/vibekit](https://github.com/superagent-ai/vibekit) | ![](https://img.shields.io/github/stars/superagent-ai/vibekit?style=flat-square&logo=github) | Coding agent sandbox with data redaction and observability |
| [bfly123/claude_code_bridge](https://github.com/bfly123/claude_code_bridge) | ![](https://img.shields.io/github/stars/bfly123/claude_code_bridge?style=flat-square&logo=github) | Real-time multi-AI collaboration bridging Claude Code, Codex, and Gemini |
| [maxritter/claude-pilot](https://github.com/maxritter/claude-pilot) | ![](https://img.shields.io/github/stars/maxritter/claude-pilot?style=flat-square&logo=github) | Claude Code reliability wrapper with TDD enforcement |
| [iannuttall/claude-agents](https://github.com/iannuttall/claude-agents) | ![](https://img.shields.io/github/stars/iannuttall/claude-agents?style=flat-square&logo=github) | Custom subagents collection for Claude Code |
| [njbrake/agent-of-empires](https://github.com/njbrake/agent-of-empires) | ![](https://img.shields.io/github/stars/njbrake/agent-of-empires?style=flat-square&logo=github) | tmux + git worktree session manager for Claude Code, Codex, OpenCode, and Gemini CLI |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | ![](https://img.shields.io/github/stars/code-yeongyu/oh-my-openagent?style=flat-square&logo=github) | Agent harness with 46 lifecycle hooks, 26 tools, and skill/command/MCP systems |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | ![](https://img.shields.io/github/stars/ruvnet/ruflo?style=flat-square&logo=github) | Enterprise multi-agent swarm orchestration platform for Claude |
| [openai/symphony](https://github.com/openai/symphony) | ![](https://img.shields.io/github/stars/openai/symphony?style=flat-square&logo=github) | OpenAI's framework for managing isolated, autonomous coding-agent runs |
| [plandex-ai/plandex](https://github.com/plandex-ai/plandex) | ![](https://img.shields.io/github/stars/plandex-ai/plandex?style=flat-square&logo=github) | Open-source AI coding agent built for large projects and multi-file tasks |
| [trycua/cua](https://github.com/trycua/cua) | ![](https://img.shields.io/github/stars/trycua/cua?style=flat-square&logo=github) | Open-source infrastructure for Computer-Use Agents — sandboxes, SDKs, benchmarks |
| [langchain-ai/open-swe](https://github.com/langchain-ai/open-swe) | ![](https://img.shields.io/github/stars/langchain-ai/open-swe?style=flat-square&logo=github) | LangChain's open-source asynchronous coding agent for long-running tasks |
| [agent-infra/sandbox](https://github.com/agent-infra/sandbox) | ![](https://img.shields.io/github/stars/agent-infra/sandbox?style=flat-square&logo=github) | All-in-one Docker sandbox combining browser, shell, file, MCP, and VSCode for agents |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) | ![](https://img.shields.io/github/stars/kubernetes-sigs/agent-sandbox?style=flat-square&logo=github) | Kubernetes-native isolated, stateful workloads for AI agent runtimes |

## GUI & IDE

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [winfunc/opcode](https://github.com/winfunc/opcode) | ![](https://img.shields.io/github/stars/winfunc/opcode?style=flat-square&logo=github) | GUI app and Toolkit for Claude Code |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | ![](https://img.shields.io/github/stars/iOfficeAI/AionUi?style=flat-square&logo=github) | Multi-agent cowork GUI for Claude Code, Codex, and more |
| [21st-dev/1code](https://github.com/21st-dev/1code) | ![](https://img.shields.io/github/stars/21st-dev/1code?style=flat-square&logo=github) | Desktop UI for Claude Code with git worktree isolation and parallel agent execution |
| [siteboon/claudecodeui](https://github.com/siteboon/claudecodeui) | ![](https://img.shields.io/github/stars/siteboon/claudecodeui?style=flat-square&logo=github) | Web and mobile UI to manage Claude Code, Cursor CLI, and Codex sessions remotely |
| [coder/claudecode.nvim](https://github.com/coder/claudecode.nvim) | ![](https://img.shields.io/github/stars/coder/claudecode.nvim?style=flat-square&logo=github) | Neovim plugin implementing Claude Code's WebSocket MCP protocol in pure Lua |
| [musistudio/claude-code-router](https://github.com/musistudio/claude-code-router) | ![](https://img.shields.io/github/stars/musistudio/claude-code-router?style=flat-square&logo=github) | Route Claude Code requests to different LLM providers with dynamic model switching |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | ![](https://img.shields.io/github/stars/BloopAI/vibe-kanban?style=flat-square&logo=github) | Kanban board to orchestrate and track multiple coding agents in parallel |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | ![](https://img.shields.io/github/stars/farion1231/cc-switch?style=flat-square&logo=github) | Desktop app to manage API providers, MCPs, and configs for Claude Code and Codex |
| [slopus/happy](https://github.com/slopus/happy) | ![](https://img.shields.io/github/stars/slopus/happy?style=flat-square&logo=github) | Mobile and web client for Claude Code and Codex with E2E encryption and push alerts |
| [breaking-brake/cc-wf-studio](https://github.com/breaking-brake/cc-wf-studio) | ![](https://img.shields.io/github/stars/breaking-brake/cc-wf-studio?style=flat-square&logo=github) | Workflow studio for Claude Code |
| [op7418/CodePilot](https://github.com/op7418/CodePilot) | ![](https://img.shields.io/github/stars/op7418/CodePilot?style=flat-square&logo=github) | Native desktop GUI for Claude Code with chat, code, and project management |
| [The-Vibe-Company/companion](https://github.com/The-Vibe-Company/companion) | ![](https://img.shields.io/github/stars/The-Vibe-Company/companion?style=flat-square&logo=github) | Open-source Claude Code / Codex Web UI with session launch and tool approval |
| [tiann/hapi](https://github.com/tiann/hapi) | ![](https://img.shields.io/github/stars/tiann/hapi?style=flat-square&logo=github) | App for Claude Code, Codex, Gemini, and OpenCode — vibe coding anywhere |
| [ComposioHQ/open-claude-cowork](https://github.com/ComposioHQ/open-claude-cowork) | ![](https://img.shields.io/github/stars/ComposioHQ/open-claude-cowork?style=flat-square&logo=github) | Open-source Claude Cowork with 500+ SaaS app integrations |
| [zhukunpenglinyutong/idea-claude-code-gui](https://github.com/zhukunpenglinyutong/idea-claude-code-gui) | ![](https://img.shields.io/github/stars/zhukunpenglinyutong/idea-claude-code-gui?style=flat-square&logo=github) | IntelliJ IDEA Claude Code GUI plugin |
| [wbopan/cui](https://github.com/wbopan/cui) | ![](https://img.shields.io/github/stars/wbopan/cui?style=flat-square&logo=github) | Web UI for Claude Code agents |
| [opactorai/Claudable](https://github.com/opactorai/Claudable) | ![](https://img.shields.io/github/stars/opactorai/Claudable?style=flat-square&logo=github) | Web builder leveraging CLI agents (Claude Code, Codex, Gemini, Cursor) |
| [YishenTu/claudian](https://github.com/YishenTu/claudian) | ![](https://img.shields.io/github/stars/YishenTu/claudian?style=flat-square&logo=github) | Obsidian plugin embedding Claude Code with full agentic capabilities |
| [folke/sidekick.nvim](https://github.com/folke/sidekick.nvim) | ![](https://img.shields.io/github/stars/folke/sidekick.nvim?style=flat-square&logo=github) | Neovim AI sidekick with Claude Code, Codex, and Gemini integration |
| [generalaction/emdash](https://github.com/generalaction/emdash) | ![](https://img.shields.io/github/stars/generalaction/emdash?style=flat-square&logo=github) | Open-source agentic dev environment (YC W26) |
| [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | ![](https://img.shields.io/github/stars/backnotprop/plannotator?style=flat-square&logo=github) | Visual plan review and annotation tool for Claude Code and OpenCode |
| [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck) | ![](https://img.shields.io/github/stars/asheshgoplani/agent-deck?style=flat-square&logo=github) | TUI session manager for Claude Code, Gemini, OpenCode, and Codex |
| [zed-industries/claude-agent-acp](https://github.com/zed-industries/claude-agent-acp) | ![](https://img.shields.io/github/stars/zed-industries/claude-agent-acp?style=flat-square&logo=github) | Use Claude Agent SDK from any ACP client such as Zed |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | ![](https://img.shields.io/github/stars/manaflow-ai/cmux?style=flat-square&logo=github) | Ghostty-based macOS terminal with tabs and notifications for AI coding agents |
| [cline/cline](https://github.com/cline/cline) | ![](https://img.shields.io/github/stars/cline/cline?style=flat-square&logo=github) | Autonomous coding agent VS Code extension with file edits, command execution, and browser use |
| [Kilo-Org/kilocode](https://github.com/Kilo-Org/kilocode) | ![](https://img.shields.io/github/stars/Kilo-Org/kilocode?style=flat-square&logo=github) | All-in-one agentic engineering VS Code extension forked from Cline + Roo Code |

## Monitoring & Analytics

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [Maciek-roboblog/Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor) | ![](https://img.shields.io/github/stars/Maciek-roboblog/Claude-Code-Usage-Monitor?style=flat-square&logo=github) | Real-time terminal dashboard for token usage tracking with ML-based predictions |
| [chiphuyen/sniffly](https://github.com/chiphuyen/sniffly) | ![](https://img.shields.io/github/stars/chiphuyen/sniffly?style=flat-square&logo=github) | Analytics dashboard for Claude Code logs with usage stats and error breakdowns |
| [ryoppippi/ccusage](https://github.com/ryoppippi/ccusage) | ![](https://img.shields.io/github/stars/ryoppippi/ccusage?style=flat-square&logo=github) | Fast CLI to analyze Claude Code/Codex token usage and costs from local JSONL logs |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | ![](https://img.shields.io/github/stars/steipete/CodexBar?style=flat-square&logo=github) | macOS menu bar app showing usage limits for Codex, Claude, Cursor, and 10+ providers |
| [nguyenphutrong/quotio](https://github.com/nguyenphutrong/quotio) | ![](https://img.shields.io/github/stars/nguyenphutrong/quotio?style=flat-square&logo=github) | macOS menu bar app unifying Claude, Gemini, OpenAI, Qwen subscriptions with quota tracking |
| [disler/claude-code-hooks-multi-agent-observability](https://github.com/disler/claude-code-hooks-multi-agent-observability) | ![](https://img.shields.io/github/stars/disler/claude-code-hooks-multi-agent-observability?style=flat-square&logo=github) | Real-time monitoring for Claude Code agents through hook event tracking |
| [matt1398/claude-devtools](https://github.com/matt1398/claude-devtools) | ![](https://img.shields.io/github/stars/matt1398/claude-devtools?style=flat-square&logo=github) | DevTools for Claude Code: inspect session logs, tool calls, token usage, subagents |

## Learning & Reference

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts) | ![](https://img.shields.io/github/stars/Piebald-AI/claude-code-system-prompts?style=flat-square&logo=github) | Extracted and versioned system prompts for every Claude Code release |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | ![](https://img.shields.io/github/stars/shareAI-lab/learn-claude-code?style=flat-square&logo=github) | Build-from-scratch tutorial teaching AI agent patterns in 50–550 lines of Python |
| [zebbern/claude-code-guide](https://github.com/zebbern/claude-code-guide) | ![](https://img.shields.io/github/stars/zebbern/claude-code-guide?style=flat-square&logo=github) | Setup, commands, workflows, agents, skills guide |
| [disler/claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery) | ![](https://img.shields.io/github/stars/disler/claude-code-hooks-mastery?style=flat-square&logo=github) | Master Claude Code Hooks guide |
| [davidkimai/Context-Engineering](https://github.com/davidkimai/Context-Engineering) | ![](https://img.shields.io/github/stars/davidkimai/Context-Engineering?style=flat-square&logo=github) | First-principles context engineering handbook inspired by Karpathy |
| [ghuntley/how-to-build-a-coding-agent](https://github.com/ghuntley/how-to-build-a-coding-agent) | ![](https://img.shields.io/github/stars/ghuntley/how-to-build-a-coding-agent?style=flat-square&logo=github) | Workshop teaching how to build your own coding agent |
| [Meirtz/Awesome-Context-Engineering](https://github.com/Meirtz/Awesome-Context-Engineering) | ![](https://img.shields.io/github/stars/Meirtz/Awesome-Context-Engineering?style=flat-square&logo=github) | Comprehensive survey on context engineering with papers, frameworks, and guides |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) | ![](https://img.shields.io/github/stars/ykdojo/claude-code-tips?style=flat-square&logo=github) | 45 tips for Claude Code from basics to advanced |
| [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) | ![](https://img.shields.io/github/stars/davepoon/buildwithclaude?style=flat-square&logo=github) | Hub for Claude Skills, Agents, Commands, Hooks, Plugins, and Marketplace collections |
| [Cranot/claude-code-guide](https://github.com/Cranot/claude-code-guide) | ![](https://img.shields.io/github/stars/Cranot/claude-code-guide?style=flat-square&logo=github) | Complete Claude Code CLI guide, auto-updated every 2 days |
| [addyosmani/gemini-cli-tips](https://github.com/addyosmani/gemini-cli-tips) | ![](https://img.shields.io/github/stars/addyosmani/gemini-cli-tips?style=flat-square&logo=github) | Gemini CLI tips and tricks |
| [humanlayer/advanced-context-engineering-for-coding-agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents) | ![](https://img.shields.io/github/stars/humanlayer/advanced-context-engineering-for-coding-agents?style=flat-square&logo=github) | Advanced context engineering methodology for coding agents in large codebases |
| [Njengah/claude-code-cheat-sheet](https://github.com/Njengah/claude-code-cheat-sheet) | ![](https://img.shields.io/github/stars/Njengah/claude-code-cheat-sheet?style=flat-square&logo=github) | Ultimate collection of Claude Code tips, tricks, hacks, and workflows |
| [leerob/directories](https://github.com/leerob/directories) | ![](https://img.shields.io/github/stars/leerob/directories?style=flat-square&logo=github) | Find rules and MCP servers for coding agents (by Vercel's Lee Robinson) |

## Proxy & Customization

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [1rgs/claude-code-proxy](https://github.com/1rgs/claude-code-proxy) | ![](https://img.shields.io/github/stars/1rgs/claude-code-proxy?style=flat-square&logo=github) | Run Claude Code on OpenAI models |
| [fuergaosi233/claude-code-proxy](https://github.com/fuergaosi233/claude-code-proxy) | ![](https://img.shields.io/github/stars/fuergaosi233/claude-code-proxy?style=flat-square&logo=github) | Claude Code to OpenAI API Proxy |
| [steipete/claude-code-mcp](https://github.com/steipete/claude-code-mcp) | ![](https://img.shields.io/github/stars/steipete/claude-code-mcp?style=flat-square&logo=github) | Claude Code as one-shot MCP server (agent-in-agent) |
| [Piebald-AI/tweakcc](https://github.com/Piebald-AI/tweakcc) | ![](https://img.shields.io/github/stars/Piebald-AI/tweakcc?style=flat-square&logo=github) | Customize system prompts, toolsets, themes for Claude Code |
| [badrisnarayanan/antigravity-claude-proxy](https://github.com/badrisnarayanan/antigravity-claude-proxy) | ![](https://img.shields.io/github/stars/badrisnarayanan/antigravity-claude-proxy?style=flat-square&logo=github) | Proxy exposing Antigravity-provided Claude/Gemini models for Claude Code and OpenClaw |
| [automazeio/vibeproxy](https://github.com/automazeio/vibeproxy) | ![](https://img.shields.io/github/stars/automazeio/vibeproxy?style=flat-square&logo=github) | macOS menu bar app to use Claude Code and ChatGPT subscriptions with AI coding tools |
| [numman-ali/cc-mirror](https://github.com/numman-ali/cc-mirror) | ![](https://img.shields.io/github/stars/numman-ali/cc-mirror?style=flat-square&logo=github) | Isolated Claude Code variants with custom providers |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | ![](https://img.shields.io/github/stars/router-for-me/CLIProxyAPI?style=flat-square&logo=github) | Proxy server exposing Claude Code, Gemini CLI, and Codex as OpenAI-compatible APIs |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | ![](https://img.shields.io/github/stars/rtk-ai/rtk?style=flat-square&logo=github) | CLI proxy reducing LLM token consumption by 60-90% (single Rust binary) |
| [Wei-Shaw/claude-relay-service](https://github.com/Wei-Shaw/claude-relay-service) | ![](https://img.shields.io/github/stars/Wei-Shaw/claude-relay-service?style=flat-square&logo=github) | Self-hosted relay unifying Claude/OpenAI/Gemini/Droid subscriptions through one endpoint |

---

## MCP Ecosystem

MCP servers extend Claude Code with external tools and data. Configure via `claude mcp add` or `~/.claude/settings.json`.

### Core & Frameworks

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) | ![](https://img.shields.io/github/stars/modelcontextprotocol/modelcontextprotocol?style=flat-square&logo=github) | Official MCP specification, protocol schema, and documentation |
| [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) | ![](https://img.shields.io/github/stars/modelcontextprotocol/python-sdk?style=flat-square&logo=github) | Official Python SDK for building MCP servers and clients |
| [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) | ![](https://img.shields.io/github/stars/modelcontextprotocol/typescript-sdk?style=flat-square&logo=github) | Official TypeScript SDK for building MCP servers and clients |
| [tadata-org/fastapi_mcp](https://github.com/tadata-org/fastapi_mcp) | ![](https://img.shields.io/github/stars/tadata-org/fastapi_mcp?style=flat-square&logo=github) | Expose FastAPI endpoints as MCP tools |
| [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go) | ![](https://img.shields.io/github/stars/mark3labs/mcp-go?style=flat-square&logo=github) | Go MCP implementation |
| [lastmile-ai/mcp-agent](https://github.com/lastmile-ai/mcp-agent) | ![](https://img.shields.io/github/stars/lastmile-ai/mcp-agent?style=flat-square&logo=github) | Agent framework built on MCP |
| [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) | ![](https://img.shields.io/github/stars/modelcontextprotocol/inspector?style=flat-square&logo=github) | Visual developer tool for testing and debugging MCP servers in the browser |
| [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry) | ![](https://img.shields.io/github/stars/modelcontextprotocol/registry?style=flat-square&logo=github) | Community-driven app-store-style registry for discovering MCP servers |
| [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk) | ![](https://img.shields.io/github/stars/modelcontextprotocol/csharp-sdk?style=flat-square&logo=github) | Official C# SDK (with Microsoft) |
| [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) | ![](https://img.shields.io/github/stars/modelcontextprotocol/go-sdk?style=flat-square&logo=github) | Official Go SDK (with Google) |
| [modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk) | ![](https://img.shields.io/github/stars/modelcontextprotocol/java-sdk?style=flat-square&logo=github) | Official Java SDK (with Spring AI) |
| [modelcontextprotocol/rust-sdk](https://github.com/modelcontextprotocol/rust-sdk) | ![](https://img.shields.io/github/stars/modelcontextprotocol/rust-sdk?style=flat-square&logo=github) | Official Rust SDK |
| [jlowin/fastmcp](https://github.com/jlowin/fastmcp) | ![](https://img.shields.io/github/stars/jlowin/fastmcp?style=flat-square&logo=github) | Pythonic framework for building MCP servers with tools, resources, and transforms |
| [punkpeye/fastmcp](https://github.com/punkpeye/fastmcp) | ![](https://img.shields.io/github/stars/punkpeye/fastmcp?style=flat-square&logo=github) | TypeScript MCP framework |
| [mcp-use/mcp-use](https://github.com/mcp-use/mcp-use) | ![](https://img.shields.io/github/stars/mcp-use/mcp-use?style=flat-square&logo=github) | Connect any LLM to MCP servers with agents, clients, and inspector in 6 lines |
| [IBM/mcp-context-forge](https://github.com/IBM/mcp-context-forge) | ![](https://img.shields.io/github/stars/IBM/mcp-context-forge?style=flat-square&logo=github) | MCP gateway that federates REST, MCP, and A2A services with auth and admin UI |
| [metorial/metorial](https://github.com/metorial/metorial) | ![](https://img.shields.io/github/stars/metorial/metorial?style=flat-square&logo=github) | Integration platform connecting AI models to 600+ APIs via MCP with one-liner SDKs |
| [metatool-ai/metamcp](https://github.com/metatool-ai/metamcp) | ![](https://img.shields.io/github/stars/metatool-ai/metamcp?style=flat-square&logo=github) | MCP proxy aggregating multiple servers into one unified endpoint with middleware |
| [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | ![](https://img.shields.io/github/stars/punkpeye/awesome-mcp-servers?style=flat-square&logo=github) | The canonical community-curated list of MCP servers |
| [appcypher/awesome-mcp-servers](https://github.com/appcypher/awesome-mcp-servers) | ![](https://img.shields.io/github/stars/appcypher/awesome-mcp-servers?style=flat-square&logo=github) | Curated list of MCP servers organized by category |
| [open-webui/mcpo](https://github.com/open-webui/mcpo) | ![](https://img.shields.io/github/stars/open-webui/mcpo?style=flat-square&logo=github) | Simple, secure MCP-to-OpenAPI proxy server exposing MCP tools as REST endpoints |
| [punkpeye/vitemcp](https://github.com/punkpeye/vitemcp) | ![](https://img.shields.io/github/stars/punkpeye/vitemcp?style=flat-square&logo=github) | TypeScript framework for building MCP servers with hot reload and type safety |
| [agentgateway/agentgateway](https://github.com/agentgateway/agentgateway) | ![](https://img.shields.io/github/stars/agentgateway/agentgateway?style=flat-square&logo=github) | Agentic proxy and gateway for AI agents and MCP servers |
| [AmoyLab/Unla](https://github.com/AmoyLab/Unla) | ![](https://img.shields.io/github/stars/AmoyLab/Unla?style=flat-square&logo=github) | Lightweight MCP gateway converting existing servers/APIs into MCP with zero changes |
| [samanhappy/mcphub](https://github.com/samanhappy/mcphub) | ![](https://img.shields.io/github/stars/samanhappy/mcphub?style=flat-square&logo=github) | Unified hub for centrally managing and routing multiple MCP servers per endpoint |
| [modelcontextprotocol/mcpb](https://github.com/modelcontextprotocol/mcpb) | ![](https://img.shields.io/github/stars/modelcontextprotocol/mcpb?style=flat-square&logo=github) | Desktop Extensions standard for one-click local MCP server installs |

### Servers

| Repository | Stars | Description |
|:-----------|:-----:|:------------|
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | ![](https://img.shields.io/github/stars/ChromeDevTools/chrome-devtools-mcp?style=flat-square&logo=github) | Chrome DevTools for coding agents |
| [github/github-mcp-server](https://github.com/github/github-mcp-server) | ![](https://img.shields.io/github/stars/github/github-mcp-server?style=flat-square&logo=github) | Official GitHub MCP server for managing repos, issues, PRs, and Actions via AI |
| [upstash/context7](https://github.com/upstash/context7) | ![](https://img.shields.io/github/stars/upstash/context7?style=flat-square&logo=github) | Injects up-to-date, version-specific library docs and code examples into LLM prompts |
| [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | ![](https://img.shields.io/github/stars/microsoft/playwright-mcp?style=flat-square&logo=github) | Browser automation via accessibility snapshots, no vision models needed |
| [AgentDeskAI/browser-tools-mcp](https://github.com/AgentDeskAI/browser-tools-mcp) | ![](https://img.shields.io/github/stars/AgentDeskAI/browser-tools-mcp?style=flat-square&logo=github) | Browser console logs, network, errors monitoring |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | ![](https://img.shields.io/github/stars/0x4m4/hexstrike-ai?style=flat-square&logo=github) | 150+ cybersecurity tools MCP |
| [BrowserMCP/mcp](https://github.com/BrowserMCP/mcp) | ![](https://img.shields.io/github/stars/BrowserMCP/mcp?style=flat-square&logo=github) | Direct browser control MCP |
| [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) | ![](https://img.shields.io/github/stars/CoplayDev/unity-mcp?style=flat-square&logo=github) | Unity Editor integration MCP |
| [zilliztech/claude-context](https://github.com/zilliztech/claude-context) | ![](https://img.shields.io/github/stars/zilliztech/claude-context?style=flat-square&logo=github) | Code search MCP for Claude Code |
| [oraios/serena](https://github.com/oraios/serena) | ![](https://img.shields.io/github/stars/oraios/serena?style=flat-square&logo=github) | IDE-like semantic code retrieval and symbol-level editing tools for any LLM |
| [GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) | ![](https://img.shields.io/github/stars/GLips/Figma-Context-MCP?style=flat-square&logo=github) | Feeds Figma layout and styling data to AI coding agents for one-shot UI builds |
| [21st-dev/magic-mcp](https://github.com/21st-dev/magic-mcp) | ![](https://img.shields.io/github/stars/21st-dev/magic-mcp?style=flat-square&logo=github) | AI-powered UI component generation from natural language using 21st.dev library |
| [Jpisnice/shadcn-ui-mcp-server](https://github.com/Jpisnice/shadcn-ui-mcp-server) | ![](https://img.shields.io/github/stars/Jpisnice/shadcn-ui-mcp-server?style=flat-square&logo=github) | Serves shadcn/ui v4 component source, demos, and blocks for React/Vue/Svelte |
| [idosal/git-mcp](https://github.com/idosal/git-mcp) | ![](https://img.shields.io/github/stars/idosal/git-mcp?style=flat-square&logo=github) | Zero-setup remote MCP server that turns any GitHub repo into an LLM doc hub |
| [aipotheosis-labs/aci](https://github.com/aipotheosis-labs/aci) | ![](https://img.shields.io/github/stars/aipotheosis-labs/aci?style=flat-square&logo=github) | 600+ tools via unified MCP server |
| [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP) | ![](https://img.shields.io/github/stars/CursorTouch/Windows-MCP?style=flat-square&logo=github) | Windows desktop automation MCP |
| [cameroncooke/XcodeBuildMCP](https://github.com/cameroncooke/XcodeBuildMCP) | ![](https://img.shields.io/github/stars/cameroncooke/XcodeBuildMCP?style=flat-square&logo=github) | Xcode build, test, lint MCP |
| [Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp) | ![](https://img.shields.io/github/stars/Pimzino/spec-workflow-mcp?style=flat-square&logo=github) | Spec-driven workflow with web dashboard |
| [Minidoracat/mcp-feedback-enhanced](https://github.com/Minidoracat/mcp-feedback-enhanced) | ![](https://img.shields.io/github/stars/Minidoracat/mcp-feedback-enhanced?style=flat-square&logo=github) | Interactive feedback loop MCP |
| [hangwin/mcp-chrome](https://github.com/hangwin/mcp-chrome) | ![](https://img.shields.io/github/stars/hangwin/mcp-chrome?style=flat-square&logo=github) | Chrome extension MCP server reusing your browser sessions, logins, and tabs |
| [executeautomation/mcp-playwright](https://github.com/executeautomation/mcp-playwright) | ![](https://img.shields.io/github/stars/executeautomation/mcp-playwright?style=flat-square&logo=github) | Browser and API automation with screenshots, scraping, and device emulation |
| [browserbase/mcp-server-browserbase](https://github.com/browserbase/mcp-server-browserbase) | ![](https://img.shields.io/github/stars/browserbase/mcp-server-browserbase?style=flat-square&logo=github) | Cloud browser automation with Stagehand v3 for extraction and interaction |
| [laravel/boost](https://github.com/laravel/boost) | ![](https://img.shields.io/github/stars/laravel/boost?style=flat-square&logo=github) | Laravel-focused MCP |
| [supermemoryai/apple-mcp](https://github.com/supermemoryai/apple-mcp) | ![](https://img.shields.io/github/stars/supermemoryai/apple-mcp?style=flat-square&logo=github) | Apple Notes, Contacts, Maps, Reminders MCP |
| [microsoft/mcp](https://github.com/microsoft/mcp) | ![](https://img.shields.io/github/stars/microsoft/mcp?style=flat-square&logo=github) | Microsoft's official MCP catalog |
| [wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) | ![](https://img.shields.io/github/stars/wonderwhy-er/DesktopCommanderMCP?style=flat-square&logo=github) | Terminal control, file search, diff editing, and code execution from AI chat |
| [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp) | ![](https://img.shields.io/github/stars/czlonkowski/n8n-mcp?style=flat-square&logo=github) | Gives AI assistants full knowledge of 1,084 n8n nodes, templates, and docs |
| [googleapis/genai-toolbox](https://github.com/googleapis/genai-toolbox) | ![](https://img.shields.io/github/stars/googleapis/genai-toolbox?style=flat-square&logo=github) | Open-source MCP server for databases with pooling, auth, and observability |
| [BeehiveInnovations/pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server) | ![](https://img.shields.io/github/stars/BeehiveInnovations/pal-mcp-server?style=flat-square&logo=github) | Multi-model orchestration layer letting your CLI coordinate 50+ AI providers |
| [crystaldba/postgres-mcp](https://github.com/crystaldba/postgres-mcp) | ![](https://img.shields.io/github/stars/crystaldba/postgres-mcp?style=flat-square&logo=github) | Postgres index tuning, explain plans, health checks, and safe SQL execution |
| [supabase-community/supabase-mcp](https://github.com/supabase-community/supabase-mcp) | ![](https://img.shields.io/github/stars/supabase-community/supabase-mcp?style=flat-square&logo=github) | Connect AI assistants to Supabase for schema, queries, and project management |
| [bytebase/dbhub](https://github.com/bytebase/dbhub) | ![](https://img.shields.io/github/stars/bytebase/dbhub?style=flat-square&logo=github) | Zero-dependency MCP gateway for Postgres, MySQL, SQL Server, MariaDB, SQLite |
| [julien040/anyquery](https://github.com/julien040/anyquery) | ![](https://img.shields.io/github/stars/julien040/anyquery?style=flat-square&logo=github) | SQL query engine for 40+ apps (Notion, GitHub, Chrome) with MCP and MySQL modes |
| [haris-musa/excel-mcp-server](https://github.com/haris-musa/excel-mcp-server) | ![](https://img.shields.io/github/stars/haris-musa/excel-mcp-server?style=flat-square&logo=github) | Create, read, and modify Excel workbooks with charts, pivots, and formatting |
| [awslabs/mcp](https://github.com/awslabs/mcp) | ![](https://img.shields.io/github/stars/awslabs/mcp?style=flat-square&logo=github) | Suite of 20+ specialized MCP servers spanning AWS compute, data, AI, and DevOps |
| [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) | ![](https://img.shields.io/github/stars/cloudflare/mcp-server-cloudflare?style=flat-square&logo=github) | Remote MCP servers for Workers, Radar, DNS, observability, and 10+ CF services |
| [hashicorp/terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server) | ![](https://img.shields.io/github/stars/hashicorp/terraform-mcp-server?style=flat-square&logo=github) | Manage Terraform Registry, HCP workspaces, and IaC automation via MCP |
| [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) | ![](https://img.shields.io/github/stars/containers/kubernetes-mcp-server?style=flat-square&logo=github) | Native Go server for K8s/OpenShift CRUD, Helm, pod exec, and multi-cluster ops |
| [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana) | ![](https://img.shields.io/github/stars/grafana/mcp-grafana?style=flat-square&logo=github) | Query dashboards, Prometheus, Loki, and manage alerts and incidents via MCP |
| [dagger/container-use](https://github.com/dagger/container-use) | ![](https://img.shields.io/github/stars/dagger/container-use?style=flat-square&logo=github) | Isolated containerized dev environments for parallel coding agents via MCP |
| [makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server) | ![](https://img.shields.io/github/stars/makenotion/notion-mcp-server?style=flat-square&logo=github) | Official Notion API integration for pages, databases, search, and content editing |
| [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) | ![](https://img.shields.io/github/stars/sooperset/mcp-atlassian?style=flat-square&logo=github) | Confluence and Jira integration supporting both Cloud and Server/Data Center |
| [taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp) | ![](https://img.shields.io/github/stars/taylorwilsdon/google_workspace_mcp?style=flat-square&logo=github) | Control Gmail, Calendar, Drive, Docs, Sheets, and 6+ Google services via MCP |
| [korotovsky/slack-mcp-server](https://github.com/korotovsky/slack-mcp-server) | ![](https://img.shields.io/github/stars/korotovsky/slack-mcp-server?style=flat-square&logo=github) | Slack workspace access with stealth mode, DMs, threads, and smart history fetch |
| [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp) | ![](https://img.shields.io/github/stars/lharries/whatsapp-mcp?style=flat-square&logo=github) | Read, search, and send personal WhatsApp messages including media via MCP |
| [MarkusPfundstein/mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) | ![](https://img.shields.io/github/stars/MarkusPfundstein/mcp-obsidian?style=flat-square&logo=github) | Read, search, and edit Obsidian vault notes via the Local REST API plugin |
| [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) | ![](https://img.shields.io/github/stars/firecrawl/firecrawl-mcp-server?style=flat-square&logo=github) | Web scraping, crawling, search, and deep research with auto-retry and batching |
| [exa-labs/exa-mcp-server](https://github.com/exa-labs/exa-mcp-server) | ![](https://img.shields.io/github/stars/exa-labs/exa-mcp-server?style=flat-square&logo=github) | Exa-powered semantic web search, code search, and company research for AI agents |
| [luminati-io/brightdata-mcp](https://github.com/luminati-io/brightdata-mcp) | ![](https://img.shields.io/github/stars/luminati-io/brightdata-mcp?style=flat-square&logo=github) | Real-time web access and scraping for LLMs with anti-blocking via Bright Data |
| [zcaceres/markdownify-mcp](https://github.com/zcaceres/markdownify-mcp) | ![](https://img.shields.io/github/stars/zcaceres/markdownify-mcp?style=flat-square&logo=github) | Convert PDFs, DOCX, images, audio, YouTube, and web pages to Markdown |
| [blazickjp/arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server) | ![](https://img.shields.io/github/stars/blazickjp/arxiv-mcp-server?style=flat-square&logo=github) | Search, download, and analyze arXiv papers with local storage and caching |
| [antvis/mcp-server-chart](https://github.com/antvis/mcp-server-chart) | ![](https://img.shields.io/github/stars/antvis/mcp-server-chart?style=flat-square&logo=github) | Generate 26+ chart types for data visualization and analysis using AntV |
| [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) | ![](https://img.shields.io/github/stars/LaurieWired/GhidraMCP?style=flat-square&logo=github) | LLM-driven binary reverse engineering with Ghidra decompilation and analysis |
| [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) | ![](https://img.shields.io/github/stars/mrexodia/ida-pro-mcp?style=flat-square&logo=github) | Bridge IDA Pro disassembler to LLMs for AI-assisted reverse engineering |
| [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp) | ![](https://img.shields.io/github/stars/ahujasid/blender-mcp?style=flat-square&logo=github) | Control Blender 3D modeling, materials, and scene creation from Claude via MCP |
| [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) | ![](https://img.shields.io/github/stars/mobile-next/mobile-mcp?style=flat-square&logo=github) | Platform-agnostic iOS and Android automation on emulators, simulators, and devices |
| [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) | ![](https://img.shields.io/github/stars/doobidoo/mcp-memory-service?style=flat-square&logo=github) | Persistent context memory across AI sessions using semantic search and embeddings |
| [cjo4m06/mcp-shrimp-task-manager](https://github.com/cjo4m06/mcp-shrimp-task-manager) | ![](https://img.shields.io/github/stars/cjo4m06/mcp-shrimp-task-manager?style=flat-square&logo=github) | Structured task decomposition with dependency tracking and chain-of-thought for AI |
| [invariantlabs-ai/mcp-scan](https://github.com/invariantlabs-ai/mcp-scan) | ![](https://img.shields.io/github/stars/invariantlabs-ai/mcp-scan?style=flat-square&logo=github) | Security scanner for MCP servers |
| [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp) | ![](https://img.shields.io/github/stars/microsoft/azure-devops-mcp?style=flat-square&logo=github) | Azure DevOps MCP |
| [elevenlabs/elevenlabs-mcp](https://github.com/elevenlabs/elevenlabs-mcp) | ![](https://img.shields.io/github/stars/elevenlabs/elevenlabs-mcp?style=flat-square&logo=github) | ElevenLabs TTS MCP |
| [jamubc/gemini-mcp-tool](https://github.com/jamubc/gemini-mcp-tool) | ![](https://img.shields.io/github/stars/jamubc/gemini-mcp-tool?style=flat-square&logo=github) | MCP server bridging Claude Code to Gemini CLI for large-context file analysis |
| [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) | ![](https://img.shields.io/github/stars/wong2/awesome-mcp-servers?style=flat-square&logo=github) | Curated list of MCP servers with categorized directory and website |
| [grab/cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) | ![](https://img.shields.io/github/stars/grab/cursor-talk-to-figma-mcp?style=flat-square&logo=github) | MCP integration between AI agents (Cursor, Claude Code) and Figma for reading and modifying designs |
| [steipete/Peekaboo](https://github.com/steipete/Peekaboo) | ![](https://img.shields.io/github/stars/steipete/Peekaboo?style=flat-square&logo=github) | macOS CLI and MCP server for screenshots with visual Q&A via AI models |
| [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp) | ![](https://img.shields.io/github/stars/Coding-Solo/godot-mcp?style=flat-square&logo=github) | MCP server for Godot game engine with editor control and debug capture |
| [yctimlin/mcp_excalidraw](https://github.com/yctimlin/mcp_excalidraw) | ![](https://img.shields.io/github/stars/yctimlin/mcp_excalidraw?style=flat-square&logo=github) | Excalidraw MCP server and Claude Code skill for programmatic diagram creation |
| [kreuzberg-dev/kreuzberg](https://github.com/kreuzberg-dev/kreuzberg) | ![](https://img.shields.io/github/stars/kreuzberg-dev/kreuzberg?style=flat-square&logo=github) | Document intelligence: extract text, metadata, images from 97+ formats via MCP |
| [epiral/bb-browser](https://github.com/epiral/bb-browser) | ![](https://img.shields.io/github/stars/epiral/bb-browser?style=flat-square&logo=github) | CLI plus MCP server for AI agents to control Chrome with your existing login state |
| [u14app/deep-research](https://github.com/u14app/deep-research) | ![](https://img.shields.io/github/stars/u14app/deep-research?style=flat-square&logo=github) | Multi-LLM deep-research MCP server with SSE streaming and provider abstraction |
| [CodeGraphContext/CodeGraphContext](https://github.com/CodeGraphContext/CodeGraphContext) | ![](https://img.shields.io/github/stars/CodeGraphContext/CodeGraphContext?style=flat-square&logo=github) | Indexes local code into a graph database to provide deep context to AI assistants |
| [Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram) | ![](https://img.shields.io/github/stars/Gentleman-Programming/engram?style=flat-square&logo=github) | Persistent memory for coding agents with SQLite + FTS5, MCP server, HTTP, CLI, TUI |
| [ClickHouse/loom](https://github.com/ClickHouse/loom) | ![](https://img.shields.io/github/stars/ClickHouse/loom?style=flat-square&logo=github) | Self-hosted context plane for coding agents: shared memory, indexed code, and docs on ClickHouse with stale-memory detection |

---

## Contributing

Found a missing repo? Open an issue or submit a PR! Only repositories with **1,000+ stars** are listed.

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
