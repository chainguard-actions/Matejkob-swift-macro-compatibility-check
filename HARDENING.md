<!-- markdownlint-disable -->

# Hardening Report: Matejkob--swift-macro-compatibility-check/v1.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Matejkob--swift-macro-compatibility-check/v1.0.1** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the composite step's run: block puts GitHub expressions straight into the shell script: `if [ "${{ inputs.run-tests }}" = "true" ]`, `if [ "${{ inputs.major-versions-only }}" = "true" ]`, `if [ "${{ inputs.verbose }}" = "true" ]`, and `bash ${{ github.action_path }}/swift-macro-compatibility-check.sh $ARGS`. A crafted input value can break out of the quotes and run arbitrary commands. Fix: set these values in an env: block (e.g. RUN_TESTS, MAJOR_ONLY, VERBOSE) and use "$RUN_TESTS" etc. in the script, and call the script as "$GITHUB_ACTION_PATH/swift-macro-compatibility-check.sh".

Locations:

- `action.yml:29`
- `action.yml:32`
- `action.yml:35`
- `action.yml:40`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.run-tests }}" appears directly in run: block of step "Run Swift Macro Compatibility Check Script"; move to env: map

Locations:

- `action.yml:29`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.major-versions-only }}" appears directly in run: block of step "Run Swift Macro Compatibility Check Script"; move to env: map

Locations:

- `action.yml:32`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.verbose }}" appears directly in run: block of step "Run Swift Macro Compatibility Check Script"; move to env: map

Locations:

- `action.yml:35`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d6d01cb..7f7e903 100644
--- a/action.yml
+++ b/action.yml
@@ -21,23 +21,44 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Run Swift Macro Compatibility Check Script
       shell: bash
+      env:
+        RUN_TESTS: ${{ inputs.run-tests }}
+        MAJOR_ONLY: ${{ inputs.major-versions-only }}
+        VERBOSE: ${{ inputs.verbose }}
       run: |
         # Pass input values to the script
-        ARGS=""
-        if [ "${{ inputs.run-tests }}" = "true" ]; then
-          ARGS="$ARGS --run-tests"
+        ARGS=()
+        if [ "$RUN_TESTS" = "true" ]; then
+          ARGS+=(--run-tests)
         fi
-        if [ "${{ inputs.major-versions-only }}" = "true" ]; then
-          ARGS="$ARGS --major-versions-only"
+        if [ "$MAJOR_ONLY" = "true" ]; then
+          ARGS+=(--major-versions-only)
         fi
-        if [ "${{ inputs.verbose }}" = "true" ]; then
-          ARGS="$ARGS --verbose"
+        if [ "$VERBOSE" = "true" ]; then
+          ARGS+=(--verbose)
         fi
 
         # Execute the external script with the arguments
-        bash ${{ github.action_path }}/swift-macro-compatibility-check.sh $ARGS
+        bash "$GITHUB_ACTION_PATH/swift-macro-compatibility-check.sh" ${ARGS[@]+"${ARGS[@]}"}
 
 branding:
   icon: 'check-circle'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved inputs.run-tests, major-versions-only, verbose into the step's env block (RUN_TESTS, MAJOR_ONLY, VERBOSE), built args as a bash array, and invoked the script via quoted "$GITHUB_ACTION_PATH/swift-macro-compatibility-check.sh"; matches prior harden patch.

