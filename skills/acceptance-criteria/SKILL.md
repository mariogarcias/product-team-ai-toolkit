---
name: acceptance-criteria
description: Writes or reviews acceptance criteria in Given / When / Then form so every criterion is testable. Use when a user story, ticket or feature request needs acceptance criteria, or when asked "is this story ready?", "write the AC" or "make these criteria testable".
---

# Acceptance criteria

An acceptance criterion is a condition that must be true to consider a story solved. A story usually has several, and it is not done until all of them have been validated.

Turn a story or feature request into criteria that a tester, a developer and a product owner would all read the same way, and that each map to at least one test.

## Steps

1. **Find the user and the outcome.** Identify the user role and what they can do when the story is done. If CLAUDE.md lists user roles, use those names. If the story serves two roles, write separate criteria for each, or suggest splitting the story.
2. **Imagine you are receiving the finished product.** You are about to check that it does what you expected. What do you look at first? What do you try? What would make you send it back? Write those answers down as plain sentences: that is your first draft.
3. **List the rules, with an example each.** For every business rule, find a case that passes, a case that fails and the exact limit. "Up to 24 hours before" needs an answer for exactly 24 hours. If nobody has decided it, it is an open question, not something to guess.
4. **Write 3 to 6 criteria** in this form:
   > **Given** [a precondition], **when** [one action], **then** [an observable result].
   - One rule and one action per criterion. Two "when"s means two criteria.
   - The result must be observable from outside: something on screen, a saved record, a message, a notification. Never "the system handles it correctly".
   - Describe the behavior, not the clicks: "when I sign in with a wrong password", not "when I tap the field, type and tap the button".
   - If you need more than 6, the story is too big: propose how to split it.
5. **Cover the unhappy paths.** Add at least one criterion for an error or edge case. Check the domain risks in CLAUDE.md if they exist; otherwise consider invalid states, duplicates from repeated actions, empty data, offline, and one user reaching another user's data.
6. **Make every word measurable.** Replace vague words with numbers or concrete behavior:
   | Vague | Testable |
   |---|---|
   | fast | loads in under 2 seconds on 4G |
   | user-friendly | can be completed with VoiceOver |
   | shows an error | shows "That time slot is no longer available" and keeps the form filled |
   | recent | from the last 30 days |

   If the number is your proposal, mark it as an assumption.
7. **List what is out of scope**, so nobody tests or builds it by accident.
8. **Check each criterion** against the list below and fix the ones that fail.

## When Given / When / Then does not fit

- **The same rule with many values:** one criterion plus a table of inputs and expected results.
- **A condition with no action** (a time limit, a contrast level, a supported version): a one-line rule with its number.
- **A technical task:** a "done when" list.
- **An idea still being explored:** plain sentences are enough. Move to Given / When / Then before it enters a sprint.

## Quality checklist

- [ ] Each criterion has exactly one Given, one When and one Then (extra "and"s only for setup or for several results of the same action).
- [ ] Each Then can be verified by a test, manual or automated, with a clear pass or fail.
- [ ] No implementation details (no table names, endpoints or class names), unless the story is a technical task.
- [ ] No visual details such as colors, unless they are the requirement. Color is never the only signal of an error.
- [ ] At least one negative or edge-case criterion.
- [ ] Every rule has a criterion, limits included.
- [ ] No two criteria test the same thing, and none contradicts another.
- [ ] Nothing that applies to every story ("unit tests pass", "code reviewed"): that is the definition of done.
- [ ] Messages do not reveal private data, such as whether an email has an account.

## Output

Return the criteria as a numbered list (AC1, AC2...), then "Out of scope", then any open questions. When reviewing existing criteria, show each original next to its rewrite and say in one line what was wrong.

Write in the language of the story. In Spanish: **Dado** / **cuando** / **entonces**.

## Example

Story: *As a customer, I want to cancel an appointment so I don't pay for a service I no longer need.*

1. **AC1:** Given a confirmed appointment 24 hours away or more, when I cancel it, then its status changes to "Cancelled" and it no longer appears under "Upcoming".
2. **AC2:** Given an appointment less than 24 hours away, when I try to cancel it, then I see "Appointments can only be cancelled up to 24 hours before" and the appointment stays confirmed.
3. **AC3:** Given an appointment that is already completed, when I open it, then the cancel option is not shown.
4. **AC4:** Given I tap "Cancel" twice quickly, when the request finishes, then the appointment is cancelled once and I see one confirmation.

Out of scope: refunds, cancellation by the operator.

### Reviewing a criterion

> **Original:** Given a user who is not signed in, when they use a username that is not registered, then we show in red "You have entered a user that is not registered. Do you want to sign up?"
>
> **Rewrite:** Given I am not signed in, when I try to sign in with an email that has no account, then I see "Email or password is incorrect", I stay signed out and I can choose "Create account".
>
> **Why:** the structure was right, but the message told anyone which emails have an account, and the color is a design detail. The same message must appear for a wrong password.
