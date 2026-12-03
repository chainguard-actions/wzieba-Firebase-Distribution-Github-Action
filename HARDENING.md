<!-- markdownlint-disable -->

# Hardening Report: wzieba--Firebase-Distribution-Github-Action/v1.7.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **wzieba--Firebase-Distribution-Github-Action/v1.7.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag rather than a SHA digest: `image: docker://ghcr.io/wzieba/firebase-distribution-github-action:sha-344aa66`. The tag 'sha-344aa66' looks like a commit but is still a tag that can be repointed. Pin it to the digest instead, e.g. `docker://ghcr.io/wzieba/firebase-distribution-github-action@sha256:<digest> # sha-344aa66`.

Locations:

- `action.yml:41`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 06b44f2..420316a 100644
--- a/action.yml
+++ b/action.yml
@@ -38,4 +38,4 @@ branding:
   icon: 'send'
 runs:
   using: 'docker'
-  image: docker://ghcr.io/wzieba/firebase-distribution-github-action:sha-344aa66
+  image: docker://ghcr.io/wzieba/firebase-distribution-github-action:sha-344aa66@sha256:943e4685e86f1066f58ebf97ed54181aef36b618b72fb38e82d5693944507ef8

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/wzieba/firebase-distribution-github-action:sha-344aa66@sha256:943e4685e86f1066f58ebf97ed54181aef36b618b72fb38e82d5693944507ef8 (digest resolved via registry lookup; matches the prior harden). The docker:// scheme and the tag are kept inline.

