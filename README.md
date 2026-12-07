# Lumo

**Lightweight AI-native Project Workspace**

Projects, Context, and Agents — in one place.

Lumo is an open-source, lightweight AI-native project workspace that brings project management, knowledge, and AI agents together. Shared project context helps people and AI agents coordinate tasks, execute work, and build on what a project has already learned.

The longer-term vision is a Context OS for projects, where tasks, documents, conversations, and decisions provide shared context for human and agent work.

**Project status** · Early development. Product architecture and the MVP are being defined.

## Core philosophy

- **Project as Container** — Every project is a workspace for tasks, knowledge, and agents.
- **Context as Foundation** — Information is connected, searchable, reusable, and permission-aware.
- **Agent as Worker** — Agents execute tasks with persistent sessions, observable states, and traceable deliverables.
- **Plugin as Extension** — MCP, skills, runtime adapters, and connectors extend the workspace.

## Core modules

| Module | Planned capabilities |
| --- | --- |
| **Project** | Workspaces and projects, issues, tasks and subtasks, statuses, priorities, assignments, milestones, deliverables, activity, and review |
| **Knowledge** | Rich-text documents, Markdown and files, structured project data, and version tracking |
| **Context** | Link project knowledge, conversations, meeting notes, and past decisions to tasks so people and agents can find the information they need |
| **Agent** | Agent registry, runtime adapters, sessions, run lifecycle and state, execution events and logs, artifacts, and human review and approval |
| **Plugins** | MCP integrations, skills, external agent runtimes, tool registry, connectors, plugin manifests, and permissions |

## Architecture

Lumo is designed as a modular monolith. The stack below describes the planned architecture. The course demo uses the pieces needed to run the workflow.

| Layer | Planned technology |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Document editor | BlockNote |
| Search | PostgreSQL Full-Text Search |
| Agent execution | External runtime adapters |
| Real-time updates | Server-Sent Events (SSE) |
| Deployment | Docker Compose |

## Course MVP

The MVP is a runnable course demo. A sample project and a clean workspace make it easy to show how a task, its source material, an agent run, and the reviewed result fit together.

1. Open a sample project and select a task, such as drafting a weekly project update.
2. Attach the project brief and latest meeting notes as context for the task.
3. Start an agent run and show its status and the sources it received.
4. Review the draft and approve it to save the result back into the project's knowledge.

The demo is ready when a reviewer can complete this flow in the UI and trace the saved deliverable back to the task, the agent run, and the source documents. Orca is a reference for the agent layer. One runtime integration is enough for the demo.

## Development principles

- Keep Lumo lightweight by default.
- Use a modular monolith.
- Reuse existing agent runtimes.
- Keep people involved in review and approval.
- Start with structured data before adding complex knowledge graphs.
- Add extension points as concrete needs emerge.

## Vision

Make every project a shared workspace where people and AI agents can understand context, coordinate tasks, execute work, and accumulate knowledge.
