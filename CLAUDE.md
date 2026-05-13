# AI-DLC and Spec-Driven Development

OpenSpec Spec Driven Development implementation on AI-DLC (AI Development Life Cycle)

## Project Context

### Paths
- Specs (persistent): `openspec/specs/<capability>/spec.md`
- Changes (active): `openspec/changes/<name>/`
- Archive: `openspec/changes/archive/YYYY-MM-DD-<name>/`

### Change Artifacts
Each change directory contains:
- `proposal.md` — what and why
- `design.md` — how
- `tasks.md` — implementation task checklist
- `specs/<capability>/spec.md` — delta specs (changes to main specs)
- `.openspec.yaml` — change metadata (schema, creation date)

### Active Changes
- Check `openspec/changes/` for active changes
- Use `openspec list --json` to see all changes with status

## Development Guidelines
- Think in English, generate responses in Simplified Chinese. All Markdown content written to project files MUST be written in Simplified Chinese.

## Minimal Workflow
- Explore (optional, anytime): `/opsx:explore` — thinking partner for discovery, never implements
- Propose: `/opsx:propose <name>` — create a new change with all artifacts (proposal → specs → design → tasks)
- Apply: `/opsx:apply <name>` — implement tasks from tasks.md, marking each complete
- Archive: `/opsx:archive <name>` — sync delta specs to main specs, move to archive

## Development Rules
- Artifact pipeline: proposal → specs → design → tasks (dependency order enforced by schema)
- `applyRequires: tasks` — all artifacts exist but only tasks must be done to start implementation
- Follow the user's instructions precisely, and within that scope act autonomously: gather the necessary context and complete the requested work end-to-end in this run, asking questions only when essential information are missing or the instructions are critically ambiguous.

## 交互模式

默认启用认知提升交互模式（`/cc-cognitive`），根据问题类型自适应调节回答深度，优先提升认知而非直接给答案。
