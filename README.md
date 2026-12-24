# my-agents

Four Markdown roles for answering questions, investigating options and making checked changes. Bring your own assistant, language and tools. No installer, paid add-on, external service or fixed model is required by this package.

## Try it

1. In a fresh session, supply [common rules](common.md) and the [Orchestrator](roles/orchestrator.md) as instructions. For a full setup, follow the [OpenCode guide](docs/install/opencode.md) or use the mappings below.
2. Ask: “The venue is booked. Catering awaits a headcount. What is done and what is next?”
3. Expect a direct answer: the venue is booked; collect the headcount for catering. No planning interview or external action. This checks the entry point only.

## How work moves

The Orchestrator answers routine questions, coordinates handoffs and checks the result. The [Analyst](roles/analyst.md) owns research, specifications and plans. The [Worker](roles/worker.md) owns implementation and usage guidance. The [Reviewer](roles/reviewer.md) owns independent tests and findings, with a narrow exception for authorized, isolated editorial fixes. Each output has one writer at a time. Without delegation, supply all four bodies in one session and label review as a self-check. If independence is required, report the gap.

For ordinary edits, expect a short proposal and one pause for related changes. For a detailed assessment, explicitly invoke [plan-assessment](skills/plan-assessment/SKILL.md). This skill is required in every full installation. Its use is opt-in. Approve the assessment to receive a link to the saved plan and a copyable start instruction. Implementation waits until you ask to start. Without native skills, supply the skill body as instructions on explicit request. Saving and linking require a writable destination and a link the user can open.

## Client mappings

These mappings follow client documentation. Verify them on your installed version before relying on permissions, context transfer or invocation controls.

| Client | Common rules and coordinator | Specialists and planning |
|---|---|---|
| [OpenCode](docs/install/opencode.md) | `AGENTS.md` and a primary profile | Three Markdown subagents; explicitly name the skill |
| [Codex CLI](https://developers.openai.com/codex/subagents/) | Put common rules and Orchestrator in main-session instructions; keep shared rules in `AGENTS.md` and scope coordinator duties to the main thread | Use `.codex/agents/*.toml` with `name`, `description` and `developer_instructions` from each body. Install under `.agents/skills/` and set `policy.allow_implicit_invocation: false` in local `agents/openai.yaml` per the [skills guide](https://developers.openai.com/codex/skills/). Invoke `$plan-assessment`. |
| [Claude Code](https://code.claude.com/docs/en/sub-agents) | Use `CLAUDE.md` for shared rules and give the main session the Orchestrator instructions | Add `name` and `description` to each `.claude/agents/*.md` body. Install under `.claude/skills/` and invoke `/plan-assessment` per the [skills guide](https://code.claude.com/docs/en/skills). |

Check that specialists receive the common rules and only the permitted task context. Keep model choices, tool preferences and access controls local. See [acceptance examples](checks.md) for research, personal projects, work with specific requirements and missing capabilities.

## License

Original materials are licensed under [Apache-2.0](LICENSE). Optional integrations are obtained separately under their own licenses and service terms.
