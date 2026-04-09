## Workflow Meta

### Purpose

This repository is a central location for storing and managing workflow metadata for the GenSanTechLab.

### AI Tools

- **Main Driver: OpenAI Codex (5.3 or 5.4)** - Primary AI for code generation. Model to be use by OpenCode to execute epics and user stories.
- **Daily/Refactoring: GitHub Copilot (Claude Sonnet 4.6)** - AI for code generation and editing. This will be use for daily coding tasks and refactoring.
- **Workflow Configuration: Google Antigravity (Gemini 3 Flash or Claude Opus 4.6)** - AI for workflow configuration. Setting up agents, skills and tools. Responsible to create epics and user stories.
- **Agentic Tool: OpenCode** - Tool for orchestration. Responsible to execute epics and user stories.

### Sub Agents

- **Backend-Dev** - Responsible for backend development
- **Frontend-Dev** - Responsible for frontend development
- **Business-Analyst** - Responsible for epic and user stories interpretation

### Skills

- **Laravel Skill** - Skill for Laravel development. Responsible to create Laravel projects.
- **ExpressJS Skill** - Skill for ExpressJS development. Responsible to create ExpressJS projects.
- **ReactJS Skill** - Skill for ReactJS development. Responsible to create ReactJS projects.
- **NextJS Skill** - Skill for NextJS development. Responsible to create NextJS projects.
- **MongoDB Skill** - Skill for MongoDB development. Responsible to create MongoDB projects.
- **PostgreSQL Skill** - Skill for PostgreSQL development. Responsible to create PostgreSQL projects.
- **MySQL Skill** - Skill for MySQL development. Responsible to create MySQL projects.
- **.NET Skill** - Skill for .NET development. Responsible to create .NET projects.
- **SQL Server Skill** - Skill for SQL Server development. Responsible to create SQL Server projects.

### Folder Structure

```bash
├── AGENTS.md                  ← Orchestrator (universal: Codex, Goose, OpenCode, Gemini)
├── CLAUDE.md -> AGENTS.md     ← Symlink for Claude Code compatibility
├── GEMINI.md -> AGENTS.md     ← Symlink for Gemini CLI compatibility
|
├── .agents/
|   └── skills/                ← Shared skills (Gemini uses .agents/skills/ as alias)
|       ├── skill-a/
|           └── SKILL.md
|       └── skill-b/
|           └── SKILL.md
|
├── .claude/                   ← Claude Code native structure
|   ├── agents/
|   |   ├── agent1.md
|   |   └── agent2.md
|   └── skills/ -> ../.agents/skills   ← Symlink to shared skills
|
├── .gemini/                   ← Gemini CLI native structure
|   ├── agents/
|   |   ├── agent1.md
|   |   └── agent2.md
|   └── skills/ -> ../.agents/skills   ← Symlink (or use .agents/skills alias)
|
├── .opencode/                 ← OpenCode native structure
|   ├── agents/
|   |   ├── agent1.md
|   |   └── agent2.md
|   └── skills/ -> ../.agents/skills   ← Symlink to shared skills
```

---

### Step by Step Configuration
1. Pull workflow-meta repository.
2. Switch to branch where you want to derive your workflow from (e.g., project or teaching).
3. Remove capabilities not needed for your workflow else keep all.
4. Delete .git folder in the root.
5. Initialize new git repository.
6. Create a new branch for your workflow (e.g git branch -M main).
7. Stage all files and commit changes as your initial state of the project.
8. Create agents file depending on the Agentic Tool you are using, copy agents markdown file to the folder of your agentic tool of choice (e.g .opencode for OpenCode, .claude for Claude Code, .gemini for Gemini CLI).
9. Use Google Antigravity to create agents markdown files based on the tech stack of your choice (e.g `Create agents markdown files for OpenCode base on the @techstack\ and make use of @.opencode\agents\ for the sub agents needed. Add appropriate metadata for OpenCode to recognize this sub-agent.`)
10. Create skills for the agentic tool of your choice. Copy the filename of each capabilities you need and create a folder for each skill in the skills folder of your agentic tool of choice. Create `SKILL.md` file in each folder.
11. Update the `AGENTS.md` to be the main agent of you agentic tool of choice. Make use of @capabilities\ and @techstack\ to create the main agent.
12. Delete all unneccessary files and folders that are not needed for your workflow (e.g capabilities, techstack, etc.)