# WebHub Apps contributor instructions

## Before editing

1. Read the Master Blueprint in `README.md`, the active entry in `docs/MILESTONES.md`, and relevant decisions.
2. Check the current branch and working tree. Preserve existing work and verified behavior.
3. Identify the requested change and how to test it. Keep implementation within the assigned scope.

## While working

- Keep prototype versions separate in `UI Prototypes/Prototype-N/`. Preserve the folder names, spaces, and capitalization.
- Use `Uploads-Downloads/README.md` to route handoffs. Review received files before using them.
- Keep real credentials, personal data, and private links out of tracked files. Document configuration with empty values in `.env.example`.
- When a decision changes the product or architecture, update the blueprint and record the rationale in `docs/decisions/`.

## Handoff and version control

- Run the checks appropriate to the change. State what passed, what failed, and what was simulated or untested.
- For UI changes, check a phone-sized viewport, keyboard navigation, and desktop layout. Distinguish browser emulation from a real device test.
- Summarize changed files, evidence, and outstanding risks. Update the milestone when its status changes.
- Nick and Codex handle commits and pushes. Codex acts on Nick’s authorization. Other collaborators provide changes for review through their handoff folders.
