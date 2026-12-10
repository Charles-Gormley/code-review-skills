# Charlie’s code review skills

Personal code review skillset combining correctness, security, data structures and algorithms, object-oriented design, and clean-code review.

## Included skills

- `charlie-code-review`: coordinates the combined review and reports each lens separately.
- `dsa`: algorithm and data-structure guidance with references.
- `oop-design`: object-oriented design guidance and patterns.
- `clean-code`: clean-code guidance and reference material.

## Installation

Copy the four directories under `skills/` into your agent’s skills directory, preserving their sibling layout. For this setup that directory is `~/.local/share/agent-skills/`.

Invoke `charlie-code-review` and specify the repository, changes, commit range, or pull request to review.

## External prerequisites

The coordinator references the separately installed official Claude `code-review` plugin and Claude Security plugin under `~/.claude/plugins/marketplaces/claude-plugins-official/plugins/`. These plugins are not redistributed here. Claude Security also requires its actual Workflow environment; when unavailable the skill reports that the security scan did not run and continues the available review lenses.

Review source files describe the required tools, scope, and reporting behavior. Agent-specific installation and plugin availability may vary.
