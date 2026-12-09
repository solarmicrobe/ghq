# Fork Release Channels

Keep this policy on `fork-maintenance/bootstrap` so it survives stack rebuilds.

## Integration

Routine maintenance ends on the user's selected branch. Pushing rebuilt
`integration/latest` triggers `integration-release.yaml`. It replaces only the
`integration-latest` prerelease and its moving tag, using a distinct
`<upstream-version>-dev.<run>.<attempt>.g<sha>` binary version. Superseded source
commits must not replace newer builds. The build manifest binds the source SHA,
version, run, and archive SHA256 values.

Do not create a stable tag just because integration or its release workflow
changed. Check the rolling workflow and automatic Homebrew update before claiming
that a new integration build is available.

## Stable

Stable fork releases are deliberate publications based on the exact upstream
release tag's peeled SHA plus the active patches in manifest order. Do not
substitute current integration as the upstream release base. Stable tags use
`v<upstream-version>+ignore-host.symlink` for the current feature stack. Published
stable tags, archives, and checksums are not overwritten. Obtain explicit user
authorization for a corrective stable release, rather than automatically appending
a revision on every maintenance run.

## Homebrew

The canonical tap remains `solarmicrobe/homebrew-tap`:

- `solarmicrobe/tap/ghq` follows the latest stable tagged fork release.
- `solarmicrobe/tap/ghq@latest` aliases `ghq-latest` and follows successful
  `integration/latest` builds.
- Neither formula is keg-only. Selecting this tap authorizes the fork to replace
  Homebrew's `ghq` command and its completion links. Both channels may be installed,
  but only one owns the command link. To switch installed channels, unlink both
  `ghq` and `ghq-latest`, then link the selected tap formula with `--overwrite`.
  Installing or reinstalling either channel may also select it. Do not reintroduce
  keg-only isolation or change a separate Go-installed executable or shell PATH
  without user authorization.

The release workflows send `ghq_release` and `ghq_integration` repository dispatch
events respectively. Verify the receiving workflow's checksum, install, and test
steps, not merely the dispatch response. Do not move the tap or alter local PATH
selection without user authorization.
