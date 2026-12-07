# Lumo

**Lightweight AI-native Project Workspace**

Projects, Context, and Agents — in one place.

Lumo is an open-source, lightweight AI-native project workspace that brings project management, knowledge, and AI agents together. Shared project context helps people and AI agents coordinate tasks, execute work, and build on what a project has already learned.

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
| **Context** | Rich-text documents, Markdown and files, structured project data, context linking and retrieval, document and task relationships, search, and version tracking |
| **Agent** | Agent registry, runtime adapters, sessions, run lifecycle and state, execution events and logs, artifacts, and human review and approval |
| **Plugins** | MCP integrations, skills, external agent runtimes, tool registry, connectors, plugin manifests, and permissions |

## Architecture

Lumo is designed as a modular monolith.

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

## MVP workflow

1. Create a project.
2. Create and organize tasks.
3. Add project documents and files.
4. Assign a task to an AI agent.
5. Provide the agent with relevant project context.
6. Execute and monitor the agent run.
7. Review and approve the deliverable.
8. Store the result in the project's shared knowledge.

## Development principles

- Keep Lumo lightweight by default.
- Use a modular monolith.
- Reuse existing agent runtimes.
- Keep people involved in review and approval.
- Start with structured data before adding complex knowledge graphs.
- Add extension points as concrete needs emerge.

## Vision

Make every project a shared workspace where people and AI agents can understand context, coordinate tasks, execute work, and accumulate knowledge.
