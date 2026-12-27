# Install in OpenCode

This manual mapping follows OpenCode V2 [agents](https://opencode.ai/docs/agents/), [skills](https://opencode.ai/docs/skills/) and [permissions](https://opencode.ai/docs/permissions/). It is a documentation example. Test the resulting setup in a disposable workspace before using real data.

## Tested versions and limits

The OpenCode v2.6.7 tests on Windows covered the initial release (`d10954b`), not the revised rules here. Isolated fixtures and a live smoke check covered role routing, independent review, and explicit planning. They did not establish complete confinement across shell and connected tools. Browser integrations were not exercised as part of the release checks. Codex CLI and Claude Code mappings were checked against documentation only.

## Map the files

Run `opencode --version`. Check [configuration locations](https://opencode.ai/docs/config/) and back up affected files privately. For personal use the usual root is `~/.config/opencode/`. For a project trial, use `.opencode/` for profiles, skills and settings, and `AGENTS.md` at the project root. Choose one scope. Inspect inherited instructions and existing names before merging.

1. Merge [common.md](../../common.md) into `AGENTS.md` once. Verify that each role receives it. Keep local preferences separate, for example: “Reply in Spanish. Prefer local versioned manuals for library questions.” Set models in your local profile headers or settings using IDs available to you.
2. Create `agents/orchestrator.md` with this header, a blank line and the complete [Orchestrator body](../../roles/orchestrator.md):

```yaml
---
description: Coordinate requests and verify results
mode: primary
---
```

3. Create `agents/reviewer.md` with the header below followed by the [Reviewer body](../../roles/reviewer.md). Use the same header for `agents/analyst.md`, changing the description to `Investigate evidence and plan work` and appending the [Analyst body](../../roles/analyst.md) instead.

```yaml
---
description: Verify results and maintain independent tests and findings
mode: subagent
permissions:
  - action: subagent
    resource: "*"
    effect: deny
  - action: question
    resource: "*"
    effect: deny
---
```

4. For `agents/worker.md`, use the subagent header with description `Make authorized changes and check results`. Keep the `subagent` and `question` denials. Append the [Worker body](../../roles/worker.md).
5. Copy the entire [plan-assessment folder](../../skills/plan-assessment/SKILL.md) to `skills/plan-assessment/`, keeping the filename `SKILL.md`. Check other skill roots and plugins for duplicates. The explicit invocation flag hides the skill from automatic discovery in supported versions. It is not an access control.
6. Select `orchestrator` as the primary agent. To make it the default, merge this field into `opencode.jsonc` without replacing existing settings:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "orchestrator"
}
```

Allow the coordinator to launch only the intended specialists. The sample leaves file and command access to the host policy. Before use, restrict writes to assigned outputs and require approval for commands and edits where needed. Preserve stricter denials. Check effective ordered rules and saved approvals for each role, including connected tools and alternate write paths. Path rules cannot determine whether an edit preserves meaning. Use isolated copies for risky checks and keep unverified integrations disabled for restricted roles.

Authorization in the user's request is separate from OpenCode's permission prompt. The [published approval rules](https://opencode.ai/docs/permissions/#approvals) describe `Allow once` for the pending request and `Allow always` for saving the tool's proposed patterns for the project. Effective local permissions, saved approvals and prompt behavior have not been verified for these rules. Check the actual action in the interface; `edit: ask` in a file alone does not establish whether a prompt appears.

## Verify the baseline

Start a fresh session with the coordinator selected. Use [the acceptance examples](../../checks.md) with synthetic inputs:

- A1: a direct answer without extra setup. A5 and A9: check the actual reviewer context, launch permissions, authorized outputs and out-of-scope writes.
- A11: ask for related edits and check that work starts without a duplicate chat approval. Verify host prompts separately and confirm that out-of-scope files stay untouched.
- A12: say “Explicitly load the `plan-assessment` skill by ID and assess this task” followed by the fixture request. Check that corrections survive in the saved plan. The first message after approval must start with its link and give a copyable start instruction. Verify that implementation waits for that instruction or an equivalent explicit request. If loading fails, inspect discovery and permissions. Never bypass a denial.
- A14: test missing, renamed and duplicate capabilities. Repeat after updates.

## Optional integrations

Add only what solves a recurring need. Use the upstream instructions for your version, review permissions and pin trusted releases where possible. Check `opencode plugin list` and `opencode mcp list` before adding another route. [Plugins](https://opencode.ai/docs/plugins/) can run code in the host. [MCP servers](https://opencode.ai/docs/mcp-servers/) can expose additional operations or send queries externally. Keep credentials in supported local authentication mechanisms.

| Need | Example setup and cost | Check and fallback |
|---|---|---|
| Concise replies | Install the standalone [caveman skill](https://github.com/JuliusBrussee/caveman/tree/v5.1.0/skills/caveman) in `skills/caveman/`, preserving upstream license and notices (Apache-2.0). Adds style instructions. | Try a short answer with units and exceptions. A local brevity preference also works. |
| Development methods | Follow [Superpowers V2 setup](https://github.com/obra/superpowers/blob/22f0b46/.opencode/INSTALL.md) (MIT, OpenCode 2.0.4+). The plugin adds skills and startup instructions. Avoid a second manual registration. | Check that debugging gathers evidence first and A11 stays short. If procedures conflict, disable the optional integration in this setup and use the role rules. |
| Current library docs | Connect [Context7](https://github.com/upstash/context7) by one supported route, such as remote MCP at `https://mcp.context7.com/mcp`. Client code is MIT; service quotas, network and authentication apply. | Check the returned version. Use official tagged documentation when coverage differs. |
| Public code examples | Register [Vercel Grep](https://vercel.com/blog/grep-a-million-github-repositories-via-mcp.md) as remote MCP at `https://mcp.grep.app`. `gh_grep` is an example local name. Hosted service terms apply; no server redistribution license assumed. | Search a public identifier, confirm the repository and check its license. Use public repository search instead. Never send private snippets. |
| Isolated website checks | Follow [Playwright MCP](https://github.com/microsoft/playwright-mcp) local setup (Apache-2.0, Node.js 20+ and a browser). Use a disposable profile and a local server process. | Verify a fixture change with a fresh snapshot. Use another authorized interactive browser or report interaction unverified. |
| Existing browser session | Connect [browse](https://github.com/anomalyco/browse/tree/v0.5.1) via its native MCP server and Chromium extension (MIT; Firefox support varies). This can expose signed-in sessions. | Use a dedicated authorized test tab and close it afterward. If session access is unavailable, request permitted evidence or report the gap. |

For example, after approving external public queries, merge just this server entry into your existing settings:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "gh_grep": { "type": "remote", "url": "https://mcp.grep.app" }
    }
  }
}
```

Use a local preference such as “Prefer Context7 for public library lookups when it covers the target version.” Inspect the actual tools visible to each role. Confirm success with a harmless operation before relying on it. A text fetch cannot prove a browser interaction.

## Update or remove

Record the source revision and compare updated bodies with your installed copies. Reapply local headers and preferences, check upstream changes and rerun the baseline. Keep the last working version until checks pass.

To remove, switch to another working primary agent first. Restore the previous default, remove only the profiles, skill and instruction blocks you added, and reverse any dedicated integrations using their upstream instructions. Preserve shared registrations and later edits. Check discovery and the active agent in a fresh session.
