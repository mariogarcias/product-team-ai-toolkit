# Connect the toolkit to Jira

The toolkit separates writing from publishing:

1. The `product-backlog` agent writes the epics, stories and tasks. In Jira it can only **read**, to avoid duplicates and learn which work item types the project has.
2. You review them.
3. The `jira-publish` skill shows the plan, waits for your yes and creates them in Jira, parents first.

Everything works without Jira too: the agent delivers text you can paste into any tracker.

## Set up

You need a Jira Cloud account with permission to create work items in the project. Your organization may restrict which AI tools can connect; if so, ask its Jira admin.

```bash
claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp
```

Then open Claude Code, run `/mcp`, choose `atlassian` and sign in from the browser. No API token is needed.

Keep the name `atlassian`: the agent's Jira permissions use it (`mcp__atlassian__...`). With another name, or with the Atlassian connector from claude.ai, the agent still writes everything but cannot search Jira on its own. `jira-publish` does search, because it uses the tools of your session.

Add your project to `CLAUDE.md`:

```markdown
## Git and tickets
- Jira project: My-Project. Ticket key: `KEY` (e.g. KEY-123)
```

## Use

```text
> use product-backlog to create the epic "customers can reschedule their appointments", with its stories
> publish E1, S1 and S2 to Jira
```

## Safety

- Claude Code asks for permission before each Jira tool the first time. Keep it that way for the ones that create or edit.
- The skill never deletes, and does not assign, move or estimate tickets unless you ask.
- Try it first in a test project.

Reference: [Atlassian MCP server](https://github.com/atlassian/atlassian-mcp-server) and its [supported tools](https://developer.atlassian.com/cloud/rovo-mcp/guides/supported-tools/).
