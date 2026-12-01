<!-- markdownlint-disable -->

# Hardening Report: Matejkob--swift-macro-compatibility-check/v0.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Matejkob--swift-macro-compatibility-check/v0.1.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the composite step 'Check Swift package compatibility' puts GitHub Actions expressions straight into the run: script, so the shell receives the substituted input text. Offending lines: `if [ "${{ inputs.major-versions-only }}" = "true" ]; then` (line 46), `if [ "${{ inputs.verbose }}" = "true" ]; then` (line 54) and `if [ "${{ inputs.run-tests }}" = "true" ]; then` (line 69). A caller could pass an input such as `"]; malicious; [ "` to run arbitrary commands. Fix: map each input to an env var in an env: block and compare the quoted variable, e.g. `"$INPUT_VERBOSE"`.

Locations:

- `action.yml:46`
- `action.yml:54`
- `action.yml:69`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.major-versions-only }}" appears directly in run: block of step "Check Swift package compatibility"; move to env: map

Locations:

- `action.yml:46`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.verbose }}" appears directly in run: block of step "Check Swift package compatibility"; move to env: map

Locations:

- `action.yml:54`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.run-tests }}" appears directly in run: block of step "Check Swift package compatibility"; move to env: map

Locations:

- `action.yml:69`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 0d7d98a..b9c286c 100644
--- a/action.yml
+++ b/action.yml
@@ -21,8 +21,29 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Check Swift package compatibility
       shell: bash
+      env:
+        MAJOR_ONLY: ${{ inputs.major-versions-only }}
+        VERBOSE: ${{ inputs.verbose }}
+        RUN_TESTS: ${{ inputs.run-tests }}
       run: |
         # List of all swift-syntax versions
         ALL_VERSIONS=(
@@ -43,7 +64,7 @@ runs:
         )
         
         # Choose which versions to use based on input
-        if [ "${{ inputs.major-versions-only }}" = "true" ]; then
+        if [ "$MAJOR_ONLY" = "true" ]; then
           VERSIONS=("${MAJOR_VERSIONS[@]}")
         else
           VERSIONS=("${ALL_VERSIONS[@]}")
@@ -51,7 +72,7 @@ runs:
         
         # Set verbosity flag
         VERBOSE_FLAG=""
-        if [ "${{ inputs.verbose }}" = "true" ]; then
+        if [ "$VERBOSE" = "true" ]; then
           VERBOSE_FLAG="-v"
         fi
 
@@ -66,7 +87,7 @@ runs:
           if swift build $VERBOSE_FLAG; then
             echo "Build succeeded for swift-syntax $version"
             
-            if [ "${{ inputs.run-tests }}" = "true" ]; then
+            if [ "$RUN_TESTS" = "true" ]; then
               echo "Running tests with swift-syntax $version"
               if swift test $VERBOSE_FLAG; then
                 echo "Tests passed for swift-syntax $version"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

In action.yml, the step 'Check Swift package compatibility' had three inputs written straight into its run: script. Each one is now mapped in the step's env: block: inputs.major-versions-only to MAJOR_ONLY, inputs.verbose to VERBOSE, inputs.run-tests to RUN_TESTS. The script compares the double-quoted variables instead. This is the same change the previous harden made (the prior-fix finding). Nothing else in the script changed, and I didn't run the action to test it.

