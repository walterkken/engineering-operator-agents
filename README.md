# Engineering Operator Agents

Employee-style Codex skills for engineering execution, review, and multi-agent coordination.

Use this repository when agents are doing too much vague work. The main operator forces teams to question requirements, delete unnecessary work, split tasks cleanly, define acceptance evidence, and automate last.

Initial agent:

- `first-principles-engineering-operator` / 马斯克

`马斯克` is an internal employee-style nickname for this engineering review agent. It is not an affiliation, endorsement, or impersonation of Elon Musk, Tesla, SpaceX, or related organizations.

Its job is also to help other agents work better: clarify requirements, delete unnecessary work, split tasks into fast experiments, define acceptance criteria, and decide when automation is actually justified.

## Example

See [`examples/agent-task-brief.md`](examples/agent-task-brief.md) for a task brief that this operator can give to another agent.

## Install locally

```bash
mkdir -p ~/.codex/skills
ln -s "$PWD/first-principles-engineering-operator" ~/.codex/skills/first-principles-engineering-operator
```

Restart Codex after installation.

## Related Repositories

- Popular process skills: https://github.com/walterkken/popular-process-skills
- Engineering software skills: https://github.com/walterkken/doc-driven-engineering-software-skills

## Rights

This repository is published as an ownership and development record. No open-source license is granted unless a separate license file is added for a specific skill or release.
