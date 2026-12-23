# Agent System Overview

## Agent Coordination

The agent system is designed for parallel research and engineering work. All research agents are dispatched simultaneously to investigate the same project topic, each producing findings in their dedicated markdown file.

## Agent Structure

Each agent has:
- A markdown description in `.claude/agents/<name>.md`
- Tools available to it via the `tools` field
- A unique name for file naming and referencing

## Adding New Agents

To add a new agent:
1. Create a new markdown file in `.claude/agents/` with:
   - `name:` field (matching the filename)
   - `description:` field
   - `tools:` field listing available tools
2. Add the agent name to the AGENTS.md index
3. The orchestrator will automatically recognize new agents

## Agent Lifecycle

1. **Dispatch**: The orchestrator initiates all research agents in parallel
2. **Research**: Each agent independently gathers findings using its tools
3. **Output**: Findings are written to `research/<agent-name>.md`
4. **Synthesis**: The orchestrator creates `research/summary.md`
5. **Implementation**: The builder implements based on findings
6. **Review**: The reviewer validates quality
7. **Test**: The tester verifies correctness
8. **Document**: The docs-writer maintains documentation

## Tool Usage

Agents use the same tools as the main system, with access to:
- WebSearch, WebFetch for external research
- Read, Write, Edit for file operations
- Glob, Grep for pattern matching
- Bash for shell operations

## Current Agents (10 Research + 5 Supporting)

See the individual agent descriptions in `.claude/agents/` for details.