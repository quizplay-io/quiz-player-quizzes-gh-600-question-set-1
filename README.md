# GitHub Agentic AI Developer (GH-600) Practice Questions

[![Open in Quiz Player](https://img.shields.io/badge/Open_in-Quiz_Player-blue?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj48cmVjdCB3aWR0aD0iMTAwIiBoZWlnaHQ9IjEwMCIgcng9IjIwIiBmaWxsPSIjMDg5MWIyIi8+PHRleHQgeD0iNTAlIiB5PSI1MCUiIGRvbWluYW50LWJhc2VsaW5lPSJtaWRkbGUiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtc2l6ZT0iNjAiIGZpbGw9IndoaXRlIiBmb250LWZhbWlseT0iQXJpYWwsc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9ImJvbGQiPlE8L3RleHQ+PC9zdmc+)](https://quizplay.io/quiz.html?source=quizplay-io/quiz-player-quizzes-gh-600-question-set-1)

![Preview](assets/images/preview_gh600.svg)

Practice questions for the **GitHub Certified: Agentic AI Developer (GH-600)** certification exam. The set covers designing agent architecture and SDLC processes (plans, autonomy, inspectable output); tool use and environment interaction (MCP servers and allow lists, Copilot CLI and cloud agent in GitHub Actions, `GITHUB_TOKEN` permissions, OIDC, agent environments); memory, state and execution (Copilot Memory, context management, artifacts); evaluation, error analysis and tuning (reading session and workflow logs, root causes, built-in scanning); multi-agent coordination (orchestration, isolation, custom agent lifecycles, audit trails); and guardrails and accountability (hooks, least privilege, approvals, environment protection).

## Content Overview

- **52 Questions**: 42 standalone questions grouped by domain, followed by **one case study with 10 consecutive questions** (Aldermere Payments, a fictional card processor). The layout follows the real exam, which has 52 questions and a single 10-question case study. The 10 case-study questions span several domains, and the domain counts below include them.
- **Question types**: single choice, multiple choice, ordering and matching (the exam's drag-and-drop), and fill-in-the-blank with a YAML exhibit (the exam's code fill-in and drop-down). At least 8 questions use a workflow YAML, hook or MCP configuration, or log exhibit.
- **Topics (domain weights from the official study guide, with this set's question counts)**:
  - Prepare agent architecture and SDLC processes (15-20%): 9 questions
  - Implement tool use and environment interaction (20-25%): 12 questions
  - Manage memory, state, and execution (10-15%): 6 questions
  - Perform evaluation, error analysis, and tuning (15-20%): 9 questions
  - Orchestrate multi-agent coordination (15-20%): 9 questions
  - Implement guardrails and accountability (10-15%): 7 questions

## What This Does Not Cover

This set tests **decisions, configuration reading and troubleshooting**: which tool, permission or setting to use, what a workflow or hook file will do, and what a log means. It does not include hands-on labs, building agents with the Copilot SDK, billing or pricing, or Spark. It is not a substitute for the official Microsoft Learn modules or for building real pipelines yourself, and it is not exam-dump content.

## Disclaimer

> [!IMPORTANT]
> These questions are **AI-generated** for study and practice purposes. They are **not** exam dumps and do not contain actual questions from the Microsoft certification exam. Use them to test your understanding of agentic AI on GitHub, not as a substitute for official study materials.

## Sources & accuracy

- Facts are verified against **GitHub Docs** (https://github.com/github/docs), licensed CC-BY-4.0, using the snapshot at commit `39be701` dated **2026-12-17**. Each explanation ends with a link to the doc it relies on. One explanation (Q50, resolving conflicts between agents) also links a Microsoft Learn module for a concept that GitHub Docs does not cover.
- The domains and skills follow the Microsoft Learn study guide for GH-600, last updated **2026-05-13**. Where the current docs differ from the study guide (for example, the "coding agent" is now the "Copilot cloud agent", and agent secrets are now a separate "Agents" secrets type), the questions use the current docs and the explanations mention the older term.
- The exam is new and GitHub's agent features change often. If you find an error or an outdated answer, please [open an issue](../../issues).

## Usage

This repository is designed to be used with the [Quiz Player](https://quizplay.io). Click the badge above to launch the quiz directly.

## License

This content is licensed under the [GNU Affero General Public License v3.0](LICENSE).
