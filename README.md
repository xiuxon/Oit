# Oit

Build-only repo for Battle Horizon. No game code or assets live here.
The workflow checks out the private game repo with a read-only token secret and builds Android with game-ci.

Warning: this repo is public, so Actions logs and artifacts are public. Every APK from this workflow is a public test build. Release builds run private/local only.

## Required Actions secrets (names only)
- PRIVATE_REPO_TOKEN: fine-grained, read-only, private game repo only
- UNITY_LICENSE: Unity license file content for CI activation
- UNITY_EMAIL: Unity account email
- UNITY_PASSWORD: Unity account password
