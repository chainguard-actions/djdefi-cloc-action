<!-- markdownlint-disable -->

# Hardening Report: djdefi--cloc-action/8

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **djdefi--cloc-action/8** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a)/(b): the Docker action passes `${{ inputs.options }}` as runs.args. On its own that is a single argv element and would be safe, but entrypoint.sh line 4 runs it through eval: `eval "cloc $(git rev-parse HEAD) $1" | tee -a cloc.txt`. eval re-parses $1 as shell code, so a caller who controls `options` can inject commands with metacharacters like `; rm -rf /`, `$(...)` or backticks. Fix: drop eval and pass the arguments directly. For example, run `set -f` and then `cloc "$(git rev-parse HEAD)" $1`. That still word-splits the options into a list but no longer runs anything inside them.

Locations:

- `entrypoint.sh:4`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed Dockerfile without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/Dockerfile b/Dockerfile
index abaee66..a0e67cf 100644
--- a/Dockerfile
+++ b/Dockerfile
@@ -1,4 +1,4 @@
-FROM alpine:3.23
+FROM alpine:3.23@sha256:469c9ea410b9215eaee7976ba6c0639039b444be8e5d638f7abbada189971eb2
 
 ENTRYPOINT ["/usr/bin/dumb-init", "--", "/entrypoint.sh"]
 

```

Locations:

- `Dockerfile`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index c0f0f86..20a7442 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -1,4 +1,14 @@
 #!/usr/bin/env sh
 # Trust workspace
 git config --global --add safe.directory "$GITHUB_WORKSPACE"
-eval "cloc $(git rev-parse HEAD) $1" | tee -a cloc.txt
+HEAD_SHA="$(git rev-parse HEAD)"
+export HEAD_SHA
+if [ -n "$1" ]; then
+  # Fail on an unmatched quote instead of silently dropping arguments.
+  printf '%s' "$1" | xargs -r true >/dev/null || { echo "Invalid options: unmatched quote" >&2; exit 1; }
+  # Quote-aware split of the options into separate arguments without eval:
+  # shell metacharacters (; | & ` $(...)) are passed to cloc as literal text.
+  printf '%s' "$1" | xargs -r sh -c 'cloc "$HEAD_SHA" "$@"' sh | tee -a cloc.txt
+else
+  cloc "$HEAD_SHA" | tee -a cloc.txt
+fi

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

entrypoint.sh no longer uses eval. The options are split into separate arguments with xargs, which respects quotes, and passed to cloc through sh -c with "$@". Shell metacharacters in the options now reach cloc as plain text. An unmatched quote stops the script with an error. If options is empty, cloc runs on the HEAD commit alone. The script stays POSIX sh because the Alpine image has no bash. The Dockerfile base image is pinned to alpine:3.23@sha256:469c9ea4..., checked against the registry digest. This re-applies the previous harden's changes. action.yml args are unchanged.

