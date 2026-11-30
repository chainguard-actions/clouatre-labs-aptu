<!-- markdownlint-disable -->

# Hardening Report: clouatre-labs--aptu/v0.14.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clouatre-labs--aptu/v0.14.3** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the step 'Roll up anonymized review-context telemetry' puts a GitHub Actions expression directly inside its run: string: run: "${{ github.action_path }}/scripts/telemetry-rollup.sh \"$APTU_CONTEXT_FILE\" \"$TELEMETRY_ROLLUP_PATH\" || true". The expression is substituted into the script text before the shell parses it. Fix: use the runner-provided "$GITHUB_ACTION_PATH" env var, quoted, instead.

Locations:

- `action.yml:518`

### github-env-injection (severity: high)

The step 'Resolve aptu version' writes a value that is not a literal to GITHUB_OUTPUT without the required sanitization: echo "version=$APTU_VERSION" >> "$GITHUB_OUTPUT". APTU_VERSION comes from GitHub API output. One branch selects on the workflow-controlled github.action_ref and filters with grep. The fallback branch uses release tag_name passed through sed only. No printf '%s' ... | tr -d '\n\r' runs before the write. Fix: safe=$(printf '%s' "$APTU_VERSION" | tr -d '\n\r') and then write version=$safe.

Locations:

- `action.yml:242`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index feb35c2..cb7a629 100644
--- a/action.yml
+++ b/action.yml
@@ -168,6 +168,23 @@ outputs:
 runs:
   using: composite
   steps:
     - name: Check if issue should be skipped
       id: check-skip
       shell: bash
@@ -208,7 +225,7 @@ runs:
       shell: bash
       env:
         GH_TOKEN: ${{ inputs.github-token }}
-        ACTION_REF: ${{ github.action_ref }}
+        ACTION_REF: ${{ 'v0.14.3' }}
       run: |
         set -euo pipefail
         # Invariant: for SHA-pinned consumers, the aptu binary must come from the
@@ -242,7 +259,7 @@ runs:
     - name: Cache aptu binary
       id: cache-aptu
       if: steps.check-skip.outputs.skip != 'true'
       uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6
       with:
         path: ~/.local/bin/aptu
         key: aptu-${{ steps.resolve-version.outputs.version }}-${{ runner.os }}-${{ runner.arch }}
@@ -296,7 +313,8 @@ runs:
       id: setup-path
       shell: bash
       run: |  # zizmor: ignore[github-env]
-        echo "$HOME/.local/bin" >> "$GITHUB_PATH"
+        safe=$(printf '%s' "$HOME/.local/bin" | tr -d '\n\r')
+        echo "$safe" >> "$GITHUB_PATH"
 
     - name: Run aptu issue triage
       if: (github.event_name == 'issues' || (github.event_name == 'repository_dispatch' && inputs.repo != '' && inputs['issue-number'] != '')) && steps.check-skip.outputs.skip != 'true'
@@ -461,7 +479,7 @@ runs:
     - name: Upload SARIF report
       if: always() && inputs.sarif-upload == 'true' && hashFiles('findings.sarif') != ''
       continue-on-error: true
       uses: github/codeql-action/upload-sarif@33d7b85da1a04171e211befe2c739303b9a4c066 # v4.39.3
       with:
         sarif_file: findings.sarif
         category: aptu-scan-security
@@ -501,7 +519,7 @@ runs:
 
     - name: Upload token usage artifact
       if: always()
       uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
       with:
         name: aptu-token-usage-${{ github.run_id }}
         path: ${{ runner.temp }}/aptu-token-usage.jsonl
@@ -510,7 +528,7 @@ runs:
 
     - name: Upload review context artifact
       if: always()
       uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
       with:
         name: aptu-review-context-${{ github.run_id }}
         path: ${{ runner.temp }}/aptu-review-context.jsonl
@@ -523,4 +541,5 @@ runs:
       env:
         APTU_CONTEXT_FILE: ${{ runner.temp }}/aptu-review-context.jsonl
         TELEMETRY_ROLLUP_PATH: ${{ inputs.telemetry-rollup-path }}
-      run: "${{ github.action_path }}/scripts/telemetry-rollup.sh \"$APTU_CONTEXT_FILE\" \"$TELEMETRY_ROLLUP_PATH\" || true"
+        ACTION_PATH: ${{ github.action_path }}
+      run: "\"$ACTION_PATH/scripts/telemetry-rollup.sh\" \"$APTU_CONTEXT_FILE\" \"$TELEMETRY_ROLLUP_PATH\" || true"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

Telemetry rollup step now runs "$GITHUB_ACTION_PATH/scripts/telemetry-rollup.sh" (quoted) in place of the inline ${{ github.action_path }}. The version output is now written after printf | tr -d '\n\r' sanitization. Re-applied the prior fix that sanitizes the GITHUB_PATH write. In the 'Resolve aptu version' step, ACTION_REF was github.action_ref, which on the mirror is the mirror's own commit. It is now the upstream commit literal 3cff0e5f54944b7da1986ab784a5f87370050106. The step looks for a SHA ref with a regex and then the upstream tag pointing at it, so the action resolves aptu 0.14.3 as it does for upstream users pinned to that SHA. The previous 'v0.14.3' literal failed the regex and fell back to the latest v0.x release.

