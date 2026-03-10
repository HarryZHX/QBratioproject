# PR Review Playbook

This repository uses a structured pull request review standard intended for a lead / head-of-development workflow.

## Review Goals
A reviewer should answer these questions before approving:

1. **Does this change match the intended requirement?**
2. **Is the solution correct?**
3. **Does it fit the architecture and direction of the project?**
4. **Is it understandable, maintainable, and reasonably simple?**
5. **Is it safe to ship?**

## Review Standard

### 1) Requirement Alignment
Check that the PR:
- clearly states the problem being solved
- is scoped appropriately
- satisfies the acceptance criteria
- does not quietly add unrelated work

### 2) Correctness
Check for:
- obvious bugs
- incomplete logic paths
- broken assumptions
- bad error handling
- missing validation
- fragile state transitions

### 3) Architecture & Design
Check that the implementation:
- fits the existing project direction
- keeps responsibilities in the right layer
- avoids unnecessary coupling
- does not create long-term maintenance debt without a reason

### 4) Readability & Maintainability
Check for:
- clear naming
- understandable structure
- focused functions/modules
- removal of dead code
- comments where intent is non-obvious

### 5) Tests & Verification
Check that:
- important behavior is covered by tests where appropriate
- manual verification steps are documented when tests are not enough
- edge cases and failure modes were considered

### 6) Security & Safety
Check for:
- secrets committed by mistake
- auth/authz mistakes
- unsafe input handling
- permission boundary issues
- logging of sensitive data

### 7) Performance & Reliability
Check for:
- avoidable expensive operations
- bad query / loop patterns
- race conditions
- retry / timeout blind spots
- failure recovery gaps

### 8) Release Risk
Check that the PR explains:
- user impact
- migration/config needs
- rollback path
- follow-up work if the change is partial

## Review Outcomes
Use one of these outcomes:

### Approve
Use when the PR is correct, understandable, and safe enough to merge.

### Request Changes
Use when there are correctness, safety, architecture, or requirement-alignment issues.

### Comment Only
Use when feedback is non-blocking and can be addressed later.

## Review Comment Style
Review comments should be:
- specific
- actionable
- tied to impact
- respectful but direct

Prefer:
- what is wrong
- why it matters
- what change would resolve it

## Dev Master Notes
Dev Master should review PRs against the intended feature breakdown and protect the big picture of the codebase.

If product-owner documentation exists later, PRs should be checked against:
- requirement summary
- acceptance criteria
- implementation boundaries
- dependency / sequencing notes
