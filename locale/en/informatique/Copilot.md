---
schema_version: 1
uid: 01M02JG1VBTSVNQNDDXW262APN
titre: Copilot
aliases:
- GitHub Copilot
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- intelligence-artificielle
- assistance-au-developpement
- vscode
- copilot
resume: 'Situation report on GitHub Copilot in 2026: components (completion, chat, agent mode, agent cloud, CLI, code review), AI credit-based pricing and offers, activation in VS Code, models and personal keys, customization via instruction files, best practices and alternatives; refers to the Visual Studio Code course for details.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-01-23
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VBZZ1DFNE4H1T5ST2A
empreinte_source: 94269ca818c4957cdbacefd6ea443da5
---
# GitHub Copilot

> [!abstract] Objective
> Understand what GitHub Copilot has become in 2026 — a family of tools (completion, chat, agents, CLI, code review) billed in AI credits and integrated into VS Code and GitHub — how to activate it, with which models, and in what context to use it; the detailed work with agents (instructions, prompt files, custom agents, MCP, responsible workflows) is covered in chapters 19 to 24 of the course [[Visual studio code]].

> [!info] Status of the document
> Verified on August 29, 2026, on GitHub's official pages. This document replaces the 2023 procedure "Add GitHub Copilot to Visual Studio Code," which is now obsolete: the extension no longer needs to be installed, as it is integrated into VS Code, and usage has shifted from completion to agents.

See also: [[Visual studio code]], [[LLM en local]], [[Travailler avec Claude]], [[git]].

# 1. What "Copilot" Encompasses in 2026

GitHub Copilot, launched in 2021 as a code completion tool, now refers to a suite of tools sharing a subscription and model selection:

| Component | Where | What it does |
|---|---|---|
| **Completion and next-edit suggestions** | editor | proposes the next part of code or the next modification, accepted with `Tab` |
| **Chat** | editor, github.com, mobile | asks questions about code, explanations, generation, with repository context |
| **Agent mode** (*agent mode*) | editor | plans and executes a multi-file task: edits, runs commands and tests with your permission, iterates |
| **Cloud agent** (*coding agent*) | github.com | assigned an *issue* or task; works in a GitHub Actions environment and opens a *pull request* for review |
| **Copilot CLI** | terminal | command-line agent (`copilot`), scheduling (`/plan`), bounded execution |
| **Code review** | pull requests | automatic comments on a diff |
| **Spaces**, **Spark**, **Copilot Apps** | github.com | shared contexts, application generation, integrations |

What hasn't changed: Copilot **suggests**, it doesn't prove anything. Generated code must be read, understood, tested, and reviewed for security before being integrated (course [[Visual studio code]], § 19.1 and chapter 24).

# 2. Offers and Billing

As of **June 1, 2026**, GitHub bills usage in **AI credits** (1 credit = $0.01), calculated based on tokens consumed at the chosen model's rate; the old "premium requests" count persists only for certain prior annual subscriptions.

| Offer | Price (per user per month) | Content |
|---|---|---|
| **Free** | $0 | 2,000 completions and 50 chat requests per month, limited agent mode and CLI, restricted model selection |
| **Pro** | $10 | unlimited completions, cloud agent, approximately 1,500 monthly credits |
| **Pro+** | $39 | same as Pro, premium models (Opus class), approximately 7,000 credits |
| **Max** | $100 | approximately 20,000 credits; new individual sign-ups suspended in June 2026 |
| **Business** / **Enterprise** | $19 / $39 | shared credits at the organization level, controls and audit logs, data guarantees |

Key points to remember:

- **Completions** do not consume credits on paid plans; chat, agent mode, cloud agent, CLI, and code review do, proportional to the model and task length — an agent session lasting several hours costs significantly more than a chat question;
- **Students, teachers, and maintainers of open-source projects** receive a free offer superior to Free (GitHub Education);
- In spring 2026, GitHub temporarily suspended new individual sign-ups as agent demand exceeded subscription pricing; check availability and amounts on the official page before committing, as they change multiple times per year.

# 3. Activating Copilot in VS Code

1. Open VS Code (recent version: Copilot is integrated, no extension to install) and click the Copilot icon in the status bar or title bar.
2. Sign in with your GitHub account; the Free plan activates without a credit card.
3. In the Chat view, select the **mode** (*Ask*, *Edit*, *Agent*) and the **model** from the selector; available models depend on your plan.
4. Adjust what's active: `Ctrl+,` then `github.copilot.enable` to enable or disable language-specific completions, and privacy settings (`telemetry`, suggestions matching public code).
5. Verify completions appear in a file, then in the chat, ask for an explanation of a function in the open project to test context.

**Custom models.** VS Code accepts a personal API key (Anthropic, OpenAI, Google, Azure, OpenRouter…) and locally served models via Ollama: the chat and Agent mode then work with the selected model, without consuming GitHub credits—the steps for a local model are in [[LLM en local]]. Completions, however, remain on the GitHub service.

# 4. Customize behavior

The quality of an agent depends on the context and rules provided; VS Code and GitHub read versioned files in the repository:

- `.github/copilot-instructions.md` and `AGENTS.md`: project conventions, test commands, what not to touch (course [[Visual studio code]], chapter 20);
- **prompt files** (`.prompt.md`): reusable, parameterized tasks (chapter 21);
- **custom agents**: roles with limited tools and permissions (chapter 22);
- **MCP servers**: access to external tools, with associated indirect injection risks (chapter 23).

These files are also read by the cloud agent on github.com and by Copilot CLI: a single configuration serves everywhere.

# 5. Best Practices and Risks

- **Review everything**: the diff is the control boundary; an agent executing commands does so with your permissions (chapter 24 of the VS Code course).
- **Secrets**: never place a token, password, or file `.env` in the context; companies often disable chat on certain repositories.
- **Data**: on Business and Enterprise plans, prompts and suggestions are not used to train models; read the current policy for individual plans and adjust telemetry settings.
- **Public code**: enable the filter for suggestions matching public code and the reference report if intellectual property matters ([[Droits d'auteur]]).
- **Cost**: monitor credit consumption (GitHub usage page, indicator in VS Code); prefer an economic model for simple tasks and reserve premium models for longer tasks.
- **Dependency**: Copilot is not a course; in training, impose phases without an assistant so understanding precedes generation.

# 6. Alternatives

The market has expanded: **Claude Code** and the agent mode of [[Travailler avec Claude]], **Codex** by OpenAI, **Gemini CLI**, the editors Cursor and Windsurf, the Cline and Continue extensions, and fully local assistants above Ollama or llama.cpp ([[LLM en local]]). Copilot retains two advantages: native integration with GitHub (issues, pull requests, Actions) and presence in all editors; it is no longer, however, the only serious assistant or necessarily the cheapest.

# 7. Cheat Sheet

| Requirement | Where |
|---|---|
| Offers, credits, availability | <https://github.com/features/copilot/plans> |
| Usage tracking | github.com → *Settings* → *Copilot* → *Usage* |
| Enable/disable completions | parameter `github.copilot.enable` |
| Switch mode or model | VS Code Chat view selectors |
| Project instructions | `.github/copilot-instructions.md`, `AGENTS.md` |
| Cloud agent | assign an issue to `@copilot` on github.com |
| CLI | `npm install -g @github/copilot` then `copilot` |

# 8. Sources

- GitHub Copilot, offers and pricing: <https://github.com/features/copilot/plans>
- GitHub Copilot documentation: <https://docs.github.com/copilot>
- Copilot in VS Code: <https://code.visualstudio.com/docs/copilot/overview>
- AI credits billing (June 2026): <https://docs.github.com/en/copilot/reference/copilot-billing>
