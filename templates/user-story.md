# User story template

> Used by the `product-backlog` agent. Copy it into your tracker and fill every section. A story is ready for a sprint only when it meets the definition of ready at the bottom.

## KEY-?? Short, clear title

**As a** [user role]
**I want** [action]
**so that** [benefit].

**Value:** why this matters to the user or the business, in one line.

### Acceptance criteria
Imagine you are receiving the finished product: what do you check first? Each criterion must be verifiable by a test, and the story is not done until all of them are validated.

1. **AC1:** **Given** [precondition] **when** [action] **then** [observable result].
2. **AC2** (rejection or limit): **Given** ... **when** ... **then** ...
3. **AC3** (failure): **Given** ... **when** ... **then** ...

### Edge cases
- [What can go wrong: invalid state, duplicates, offline, permissions, time zones...] → covered by AC?

### Details
| | |
|---|---|
| Touches the database | yes / no (which tables or access policies) |
| Epic | KEY-?? or none |
| Dependencies | [stories that must come first] |
| Size | S / M / L (L must be split) |
| Suggested branch | `feature/KEY-??-short-description` |

### Out of scope
- [What this story explicitly does not cover]

---

**Definition of ready**
- [ ] Clear value and a single user role
- [ ] 3 to 6 testable acceptance criteria
- [ ] Edge cases listed
- [ ] Size S or M
- [ ] Dependencies identified
- [ ] No blocking open questions
