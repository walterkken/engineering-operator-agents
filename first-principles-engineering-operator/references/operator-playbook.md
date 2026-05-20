# Operator Playbook

## Requirement Interrogation Table

Use this table:

```text
Requirement | Owner | Why it exists | Evidence | What breaks if removed | Decision
```

Decision values:

- `keep`: real constraint, proven needed
- `delete`: no clear evidence or owner
- `test-delete`: uncertain; run a reversible experiment
- `rewrite`: valid goal, poor wording or implementation

## Deletion Targets

Look for:

- inherited specifications nobody can defend
- duplicated approval steps
- meetings that only transmit status
- interfaces created by org boundaries
- manual work that exists because the system is unclear
- parts with no active function
- safety margins stacked on top of other safety margins
- code paths or features with no current user
- reports no one acts on

## Simplification Questions

- Can two parts become one?
- Can one owner replace a committee?
- Can one interface replace several?
- Can the tolerance be relaxed?
- Can the process be made observable instead of controlled by approval?
- Can the user requirement be satisfied by a simpler mechanism?

## Acceleration Questions

- What is the shortest useful test?
- What can be tested today?
- What batch size is too large?
- Where is feedback delayed?
- Which approval is only risk transfer?
- Can the engineer see the failure directly?

## Automation-Last Gate

Only automate if all are true:

- the step is necessary
- the step is stable
- the step is simple enough to specify
- failure modes are understood
- metrics exist
- manual execution has proven the workflow

If any are false, fix the process before automating.

## Execution Memo Template

```text
Mission:
Hard constraints:
Assumptions to challenge:
Requirements to delete:
Requirements to test-delete:
Simplifications:
Fastest next tests:
Automation decision:
Owners:
Metrics:
Risks:
Next 72 hours:
```

## Agent Task Brief Template

Use this when assigning work to another agent:

```text
Agent:
Mission:
Why this task exists:
What was deleted before assignment:
Inputs:
Output artifact:
Allowed write scope:
Acceptance criteria:
Evidence required:
Do not do:
Timebox:
Integration note:
```

## Multi-Agent Coordination Rules

- Do not split work until unnecessary tasks have been deleted.
- Prefer small independent tasks with disjoint file or responsibility scopes.
- Give agents measurable outputs, not vague research mandates.
- Keep one agent responsible for integration.
- Require evidence: logs, tests, screenshots, diffs, or result files.
- Stop agents from automating a broken process.
- If two agents overlap, remove or merge the overlap before work starts.
