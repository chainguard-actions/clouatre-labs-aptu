<!-- markdownlint-disable -->

# Hardening Report: clouatre-labs--aptu/v0.14.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clouatre-labs--aptu/v0.14.4** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: the 'Roll up anonymized review-context telemetry' step puts a GitHub expression straight into its run: script: `run: "${{ github.action_path }}/scripts/telemetry-rollup.sh \"$APTU_CONTEXT_FILE\" \"$TELEMETRY_ROLLUP_PATH\" || true"`. Use the double-quoted env var "$GITHUB_ACTION_PATH" instead, or set it through env:.

Locations:

- `action.yml:528`

### github-env-injection (severity: high)

The 'Setup PATH' step writes the inherited process env var $HOME to $GITHUB_PATH (`echo "$HOME/.local/bin" >> "$GITHUB_PATH"`) without the sanitization pipeline `printf '%s' ... | tr -d '\n\r'`. A composite action inherits its env from the calling workflow, and the script reads HOME without setting it, so this check treats HOME as workflow-controlled. Strip newlines from the value before writing it.

Locations:

- `action.yml:301`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

I fixed both findings in action.yml. I haven't run the action to test either change.

1. script-injection: The telemetry rollup step no longer puts the `${{ github.action_path }}` expression into its script. It now calls `"$GITHUB_ACTION_PATH/scripts/telemetry-rollup.sh"`, quoted, which is the same location. Its arguments and the trailing `|| true` are unchanged.

2. github-env-injection: The Setup PATH step now removes newline and carriage-return characters from `$HOME` with `printf '%s' | tr -d '\n\r'` before writing `$HOME/.local/bin` to `$GITHUB_PATH`. A normal home directory comes out the same, so the step behaves as before.

