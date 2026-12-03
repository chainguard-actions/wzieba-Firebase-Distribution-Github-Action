<!-- markdownlint-disable -->

# Hardening Report: wzieba--Firebase-Distribution-Github-Action/v1.6.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **wzieba--Firebase-Distribution-Github-Action/v1.6.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: docker://ghcr.io/wzieba/firebase-distribution-github-action:sha-3379bab`. The tag looks like a commit hash, but it is still a tag that can be re-pushed. Pin it as `ghcr.io/wzieba/firebase-distribution-github-action@sha256:<64-hex digest> # sha-3379bab`.

Locations:

- `action.yml:42`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 5d4568e..ab010cf 100644
--- a/action.yml
+++ b/action.yml
@@ -38,6 +38,6 @@ branding:
   icon: 'send'
 runs:
   using: 'docker'
-  image: docker://ghcr.io/wzieba/firebase-distribution-github-action:sha-3379bab
+  image: docker://ghcr.io/wzieba/firebase-distribution-github-action:sha-3379bab@sha256:9aa8519f67390975e6d4d3a18e788df2e79354d1a25607f5f84cfe87a572a754
 # Uncomment below for easier debugging
 # image: 'Dockerfile'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to its digest, keeping the docker:// scheme and the tag: docker://ghcr.io/wzieba/firebase-distribution-github-action:sha-3379bab@sha256:9aa8519f67390975e6d4d3a18e788df2e79354d1a25607f5f84cfe87a572a754. I got the digest from the registry with lookup_container_digest, and it matches the one the previous harden used.

