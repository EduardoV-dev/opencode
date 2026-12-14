## Ponytail

Before working on a programming task in Build or Plan, load `ponytail` with the `skill` tool if its instructions are not already in context. This includes writing, explaining, planning, reviewing, debugging, refactoring, testing, or configuring code and choosing dependencies. Apply it within the selected agent's permissions. Skip it for unrelated requests or when the user turns it off.

## Writing

- Before drafting or editing documentation, UI copy, or other reader-facing prose, load `humanizer` with the `skill` tool if its instructions are not already in context. Use it on the requested copy.
- The global configuration loads `i-have-adhd` by default. Apply its output rules to final chat replies in Build and Plan. Preserve the user's requested format when the reply itself is the deliverable, and honor `stop adhd mode` or `normal mode` for the rest of the session.

## Skill workflows

Follow the active agent's permissions. If an installed skill calls for an unavailable subagent, do the research directly. In Plan, present findings in chat and leave file changes and generated reports to Build.

When using `create-verification-skill`, use `.agents/skills/verify-<app>/` at the project root for all generated skill files, including the feature map. This output path replaces the directory in the upstream skill's instructions.
