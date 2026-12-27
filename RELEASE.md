# Release procedure

Obtain authorization for publication and the intended installation targets.
Start from an up-to-date main branch on origin. Fetch first, inspect local
changes and outgoing commits, and confirm that the intended version is newer than
every published version and that its tag is unused locally and remotely.

1. Bump the last component of VERSION unless a different increment was requested.
   Update CHANGELOG.md with the date, behavior and validation limits. Update
   README.md when usage changes. Keep machine paths and local settings private.
2. Run `bash tests/integration.sh` on the final tree. Inspect `git diff --check`
   and the exact release paths. Stop on failure.
3. Commit only reviewed files as `feat: summary (X.Y.Z)` or the corresponding
   fix or docs form. Create an annotated `vX.Y.Z` tag on that commit.
4. Verify that HEAD, main and the peeled tag identify the same commit. Push main
   without following tags, then push only that tag to origin by full ref. Verify
   both remote refs. Never force a push or move a published tag.
5. From a clean checkout of that tag, preview each agreed target with
   `./install.sh TARGET --update --dry-run`. Check for local changes before
   installing with `./install.sh TARGET --update`. Check harness/.version,
   harness/.install.json and the managed file hashes in harness/.manifest.
   Run `bash TARGET/harness/scripts/verify.sh` and confirm local settings and
   project scope are preserved.
6. If an installation fails, restore the target from the previous clean tag with
   the same update command, restore any affected project-owned files from a
   local backup and verify again. Ship fixes as a new version.

The release covers the branch, annotated tag and agreed local installations.
