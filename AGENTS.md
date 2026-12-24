# Repository instructions

## Documentation is part of done

Keep version-controlled documentation accurate in the same change as the implementation.

- Maintain a discoverable **user guide** for the actual end users/operators: complete current feature and workflow inventory, task-based instructions, prerequisites, limitations, errors and troubleshooting. For a library or CLI, document consumer usage; for a website, cover owner/editor workflows and any user-facing functionality. Mark planned or experimental features honestly.
- Maintain a discoverable **developer guide**: reproducible setup, dependencies, configuration and environment-variable names (no values or secrets), architecture and data flow, key modules/contracts, build/test/lint commands, migrations, deployment/rollback, troubleshooting and relevant decisions. Scale depth to the project.
- Reuse existing documentation structure and language. README must link to both guides or clearly identify their sections. If either is missing, establish the smallest useful, verified version before calling work complete. Do not overwrite existing guidance or invent unsupported behavior.
- For every change, assess effects on users, developer workflows, APIs, config, data, operations and behavior. Update all affected guides, examples and relevant changelog/release notes in the same PR. If nothing changes, explicitly record "Documentation: no impact" with a specific reason in the PR/hand-off; never make meaningless doc edits.
- Verify documented commands, routes, permissions, flags and examples against the actual code/config and run applicable tests or link checks. Distinguish unverified assumptions and known gaps; report blockers instead of claiming completeness.
- When a Linear issue exists, use its acceptance criteria for documentation impact and link the PR/docs in the issue's hand-off. Keep actual technical/user documentation in the repository; don't copy sensitive content into Linear or public docs. Do not create duplicate issues, mark incomplete work Done, merge, or deploy without approval.
