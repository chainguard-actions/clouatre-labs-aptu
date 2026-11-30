<!-- markdownlint-disable -->

# Hardening Report: clouatre-labs--aptu/v0.14.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clouatre-labs--aptu/v0.14.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Roll up anonymized review-context telemetry' step puts a GitHub Actions expression straight into its run: string: run: "${{ github.action_path }}/scripts/telemetry-rollup.sh \"$APTU_CONTEXT_FILE\" \"$TELEMETRY_ROLLUP_PATH\" || true". The expression is substituted into the script text before bash parses it. Fix: use the runner-provided "$GITHUB_ACTION_PATH" (double-quoted), or pass the value through an env: entry and quote it.

Locations:

- `action.yml:508`

### github-env-injection (severity: high)

The 'Setup PATH' step in this composite action writes the process env var $HOME, inherited from the calling workflow and not set in this script, to $GITHUB_PATH without sanitizing it first: echo "$HOME/.local/bin" >> "$GITHUB_PATH". Under this check, any inherited env var counts as workflow-controlled, so the newline-stripping step is required. Fix: safe=$(printf '%s' "$HOME/.local/bin" | tr -d '\n\r'); echo "$safe" >> "$GITHUB_PATH".

Locations:

- `action.yml:281`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 73b1892..cc50d97 100644
--- a/action.yml
+++ b/action.yml
@@ -168,6 +168,23 @@ outputs:
 runs:
   using: composite
   steps:
     - name: Check if issue should be skipped
       id: check-skip
       shell: bash
@@ -224,7 +241,7 @@ runs:
     - name: Cache aptu binary
       id: cache-aptu
       if: steps.check-skip.outputs.skip != 'true'
       uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6
       with:
         path: ~/.local/bin/aptu
         key: aptu-${{ steps.resolve-version.outputs.version }}-${{ runner.os }}-${{ runner.arch }}
@@ -277,8 +294,9 @@ runs:
       if: steps.check-skip.outputs.skip != 'true'
       id: setup-path
       shell: bash
-      run: |  # zizmor: ignore[github-env]
-        echo "$HOME/.local/bin" >> "$GITHUB_PATH"
+      run: |
+        safe_path=$(printf '%s' "$HOME/.local/bin" | tr -d '\n\r')
+        printf '%s\n' "$safe_path" >> "$GITHUB_PATH"
 
     - name: Run aptu issue triage
       if: (github.event_name == 'issues' || (github.event_name == 'repository_dispatch' && inputs.repo != '' && inputs['issue-number'] != '')) && steps.check-skip.outputs.skip != 'true'
@@ -443,7 +461,7 @@ runs:
     - name: Upload SARIF report
       if: always() && inputs.sarif-upload == 'true' && hashFiles('findings.sarif') != ''
       continue-on-error: true
       uses: github/codeql-action/upload-sarif@6f2ac81f5cd81fe351a197ba0b00d91d03cd2aee # v4.39.0
       with:
         sarif_file: findings.sarif
         category: aptu-scan-security
@@ -483,7 +501,7 @@ runs:
 
     - name: Upload token usage artifact
       if: always()
       uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
       with:
         name: aptu-token-usage-${{ github.run_id }}
         path: ${{ runner.temp }}/aptu-token-usage.jsonl
@@ -492,7 +510,7 @@ runs:
 
     - name: Upload review context artifact
       if: always()
       uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
       with:
         name: aptu-review-context-${{ github.run_id }}
         path: ${{ runner.temp }}/aptu-review-context.jsonl
@@ -505,4 +523,4 @@ runs:
       env:
         APTU_CONTEXT_FILE: ${{ runner.temp }}/aptu-review-context.jsonl
         TELEMETRY_ROLLUP_PATH: ${{ inputs.telemetry-rollup-path }}
-      run: "${{ github.action_path }}/scripts/telemetry-rollup.sh \"$APTU_CONTEXT_FILE\" \"$TELEMETRY_ROLLUP_PATH\" || true"
+      run: "\"$GITHUB_ACTION_PATH/scripts/telemetry-rollup.sh\" \"$APTU_CONTEXT_FILE\" \"$TELEMETRY_ROLLUP_PATH\" || true"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

Both fixes are in action.yml.

1. Telemetry rollup step (script-injection): the run: line no longer pastes the github.action_path expression into the script. It now calls the script through "$GITHUB_ACTION_PATH/scripts/telemetry-rollup.sh", double-quoted. The arguments and the trailing '|| true' are unchanged.

2. Setup PATH step (github-env-injection): "$HOME/.local/bin" now has newlines and carriage returns removed with tr -d '\n\r' before it is written to $GITHUB_PATH. I also removed the zizmor ignore comment that was hiding this check.

Both changes match the previous harden's patch. The other changes in that patch only touched pinned uses: lines, and those are already pinned to full SHAs here. The patch also added 17 lines near line 168, but the diff didn't show what they were, so I couldn't re-apply them. I haven't run the action to test these changes.

