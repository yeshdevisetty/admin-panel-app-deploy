# Admin Panel App build harness

Public workflow instructions only. Application source stays in a private repository and is checked out with a repository-scoped read-only deploy key. Manual dispatch only; no pull-request builds.

Build stdout/stderr, diagnostics and binaries are encrypted with age before upload. Only the recipient private key on the owner's inf machine can decrypt them. No plaintext artifacts, source archives, build caches, or releases are published here. Encrypted artifacts expire after seven days. Platform/toolchain metadata and repository identity remain visible in workflow logs.

The private app repository provides the one-command dispatch, encrypted-result collection and authenticated download-portal publishing. Default builds are Android debug and iOS simulator, not signed store releases.

## Silent runs

Every workflow here runs its `run:` steps through the `silent` shell, so the public log shows a
step's script and its exit code, never its output. The output goes to a private log that the
job's last step encrypts with `age` for the owner and uploads as the artifact
`silent-log-<job>-<n>` (kept 7 days). Masks (`::add-mask::`) and the workflow's own
`::error::` / `::warning::` lines still reach the public log; step summaries go to the private
log.

Read a run's private log on inf:

    silent-log OWNER/REPO RUN_ID [JOB]

The key is `/root/.config/buildkit/silent-logs.agekey` on inf. Its public half is the
repository variable `SILENT_LOG_RECIPIENT`. A new workflow is made silent with
`python3 /root/wt/harness/silentify.py <workflow.yml>`, and `silent-selftest.yml` in
hasanraza504/jarvis-admin-deploy checks the behaviour on ubuntu and macOS.
