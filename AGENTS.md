# Project instructions

## Model and delegation

- Use the configured default developer (gpt-6-luna, low reasoning) for ordinary features, fixes, refactoring, documentation, and tests. Use low or medium reasoning for straightforward work.
- Delegate to the solver agent (gpt-6.2-astra, high reasoning) for complex debugging, architecture, difficult integrations, multi-file changes, performance work, or after two focused failed attempts.
- For substantial or escalated changes, ask the reviewer agent (gpt-6-luna, medium reasoning) to inspect the diff independently. The reviewer is read-only.
- Delegate sequentially by default: finish the solver's work before requesting review. Do not use agents for routine tasks or parallelize without a clear independent need.
- In Codex, request a named agent directly, for example, “Delegate this to the solver agent” or “Have the reviewer inspect the diff.” Use /subagents in the CLI to inspect active or completed agent work.

## Code quality

- Follow the conventions of the chosen stack once the project requirements establish it. Do not introduce a framework or dependency without a task need.
- Make the smallest complete change, preserve existing behavior, and handle relevant failure cases.
- Keep secrets out of source control and avoid logging credentials or sensitive data.
- Add or update focused tests for changed behavior when a test setup exists.

## Token and context efficiency

- Inspect repository status and targeted paths first. Avoid broad scans and reading unrelated files.
- Exclude dependencies, generated output, and build artifacts from searches. Use targeted searches and the narrowest relevant test command.
- Summarize command output, avoid repeated failed approaches, and stop exploration once the relevant code path is clear.
- Use low reasoning for routine work, escalate only when the rules above apply, and keep reports concise.

## Testing and validation

- Run focused tests or checks for code changes and report what ran and any gaps.
- Do not claim a check passed unless it was actually run. If no relevant test exists, say so.

## Git practices

- Check git status before and after changes. Keep changes scoped to the task.
- Do not rewrite history, discard user changes, or commit unless explicitly requested.
- Review the staged or unstaged diff before reporting completion.

## Final report

- State the result, key files changed, checks run, and any remaining issue in a concise response.
