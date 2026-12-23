# How product-backlog writes epics, stories and tasks

The agent combines a few known practices. This page says which ones, what each is used for and where it comes from.

| Practice | What the agent uses it for | Source |
|---|---|---|
| **Imagine receiving the product** | The first draft of the acceptance criteria: what would you check? | [User stories - Criterios de aceptación](https://www.youtube.com/watch?v=gc8UWGh2_v8), Enciende la Luz (video, Spanish) |
| **Given / When / Then** | The form of each criterion: precondition, action, result | Same video, and [GOV.UK](https://technology.blog.gov.uk/2015/03/04/creating-better-acceptance-criteria-for-user-stories/) |
| **Not done until every criterion is validated** | The definition of done | Same video |
| **As a / I want / so that** | The story: role, need and benefit | [Atlassian](https://www.atlassian.com/es/agile/project-management/user-stories) |
| **Example Mapping** | Finding rules, examples and questions before writing | [Cucumber](https://cucumber.io/blog/example-mapping-introduction) |
| **INVEST** | The check before delivering, with a fix for each failure | [Bill Wake's mnemonic](https://en.wikipedia.org/wiki/INVEST_(mnemonic)) |
| **SPIDR** | Splitting by paths, rules, data, interfaces or a spike | [Mountain Goat Software](https://www.mountaingoatsoftware.com/blog/five-simple-but-powerful-ways-to-split-user-stories) |
| **One rule per scenario, behavior over clicks** | Criteria that survive a redesign | [Gherkin best practices](https://github.com/andredesousa/gherkin-best-practices) |
| **Epics with an end** | Telling an epic from a category | [Atlassian Community](https://community.atlassian.com/forums/App-Central-articles/The-Complete-Guide-to-Jira-Epics-From-Definition-to-Execution/ba-p/3173776) |

## Decisions of our own

- **Plain sentences are fine while an idea is being explored.** Given / When / Then is required before a sprint, as [Scrum.org suggests](https://www.scrum.org/resources/blog/escribe-buenos-criterios-de-aceptacion-para-historias-de-usuario).
- **The spike goes last when splitting.** It teaches the team something but gives nothing to the user.
- **3 to 6 criteria per story.** It is a working limit, not a standard: more than that usually means two stories.
- **Error messages do not reveal who has an account.** The video's example tells the user that a username is not registered. It is a good example of the structure, but in a real sign-in that message helps an attacker find valid accounts, so [OWASP recommends a generic one](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).
- **Writing and publishing are separate.** The agent drafts, a person approves and the `jira-publish` skill creates. See [Jira](jira.md).
