# Fix (CI, 0.11.0): master CI hangs on the cache, agent CI gets 403

## Problems

The first CI runs after the 0.11.0 push had two problems.

1. **Master: the "Test" job never ended.** The tests themselves had
   finished. The job hung in the step "Post Cache cargo registry", which
   kept printing `Sent 0 of 989677511 (0.0%)`.
   - `actions/cache` v6.1.0 tried to upload almost 1 GB (`~/.cargo` plus
     `target/`) to GitHub's cache service, and never got a byte across from
     the self-hosted runner.
   - With v4.3.0 this had still worked. The newer major versions talk to
     GitHub's new cache service.
   - The job had no time limit, so the runner stayed blocked.
2. **Agent: lint, test and the dependency check failed.**
   ```
   fatal: unable to access 'https://github.com/cybermoon-nl/lunarscope-master/': The requested URL returned error: 403
   ```
   Since 0.11.0 the agent gets the modules from the master repo (tag
   `modules-v0.3.0`). The `MODULES_READ_TOKEN` secret only had access to
   the old `lunarscope-modules` repo.

## Fix

- **No more `actions/cache`** in either repo (master: 5 steps, agent: 3).
  - The runner is self-hosted, so `~/.cargo` (registry and git checkouts)
    already stays on the machine between runs.
  - Each job now writes its build output to
    `~/.cache/lunarscope-ci/<repo>/<job>` through `CARGO_TARGET_DIR`. That
    folder lies outside the workspace, so it survives the checkout's
    clean. There is one folder per job, so jobs with other flags don't
    rebuild each other's output.
  - This is faster than a cache: nothing is downloaded or uploaded.
- **Release paths:** the upload of the release binary (artifact and GitHub
  Release) now uses `${{ env.CARGO_TARGET_DIR }}/release/...`.
- **Time limit:** every job got `timeout-minutes: 30`, so a hang now fails
  the job instead of blocking the runner forever.
- **Token (on GitHub, by hand):** give the fine-grained token behind
  `MODULES_READ_TOKEN` read access (Contents: read) to `lunarscope-master`.

## Also: RUSTSEC-2026-0620 (agent)

On the second run, `cargo audit` in the agent found RUSTSEC-2026-0620
(published 2026-11-29):

- **Where:** `curve25519-dalek` 5.0.0, which comes in via `ed25519-dalek`
  for the update signatures.
- **What:** a scalar multiplication bug in the AVX-512 backend.
- **Fix:** `cargo update -p curve25519-dalek --precise 5.1.0`. Only
  `Cargo.lock` changes. After the update, the agent passes 80/80 tests
  (`--locked`) and `cargo audit` reports nothing.
- **Cooldown:** the 7-day Dependabot cooldown doesn't apply to security
  fixes.

The master and the modules don't use this crate.

## Also: cargo-deny refused the new git source (agent)

The agent's dependency check stopped with
`error[source-not-allowed]: detected 'git' source not explicitly allowed`
(`sources FAILED`). The reason is that `deny.toml` still allowed only
`https://github.com/cybermoon-nl/lunarscope-modules` under
`[sources] allow-git`.

That entry now reads `https://github.com/cybermoon-nl/lunarscope-master`.
`git grep` finds no other references to the old repo. cargo-deny isn't
installed locally, so this check runs only in CI.

## Also: the release job could not create the GitHub Release

When the tags `RELEASE-v0.11.0` and `RELEASE-v0.6.0` were pushed, the
build worked, but `softprops/action-gh-release` stopped with:

```
GitHub release failed with status: 403
Resource not accessible by integration
```

- **Why:** the workflows had no `permissions` block, so the organisation's
  default applied, and that default is a read-only `GITHUB_TOKEN`. Creating
  a release needs `contents: write`.
- **Fix:** both `ci.yml` files now say at the top `permissions: contents:
  read`, and only the `build` job gets `contents: write`. All other jobs
  only read; artifacts use the runner's own token. Both files still parse.

## Checks

| Check | Result |
|-------|--------|
| Both `ci.yml` files parse (`yaml.safe_load`) | yes |
| No `actions/cache` step left | 0 (only in comments) |
| Every job has `timeout-minutes: 30` | master 9/9, agent 6/6 |
| CI on GitHub | still to run after the push |

## Note

`~/.cache/lunarscope-ci` grows with every new dependency version. If disk
space runs low on the runner, you can safely empty it with
`rm -rf ~/.cache/lunarscope-ci`. The next run then builds from scratch.
