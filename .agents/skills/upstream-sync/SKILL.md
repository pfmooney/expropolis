---
name: upstream-sync
description: Sync exPropolis with oxidecomputer/propolis while preserving the fork's exclusions and documenting the sync.
---

# Sync from Propolis

Use the maintainer's preferred tools (including jj) and requested groupings.

## Select changes

1. Fetch from the specified remote or URL, defaulting to the configured
   `oxidecomputer/propolis` remote. Ask if unclear. Pin the requested revision
   or the default branch tip.
2. Verify that `upstream-sync` matches the [README](../../../docs/upstream-sync/README.md)
   and is an ancestor of the target. Resolve discrepancies before proceeding.
3. Review `upstream-sync..<target>` in order. Exclude the server and its API,
   CLI and client, Crucible, Omicron, PHD, Buildomat and Oxide packaging.
   Port only relevant parts of mixed commits. Keep disabled integrations
   such as Falcon disabled even where source remains.

## Cherry-pick in dependency order

When proposing groups, combine related changes such as a feature and its
fixes. Keep independent changes separate even if grouped in a pre-sync report.
The person performing the sync is the committer.

- **Single commit** — Preserve the author name, email, author date and full
  message verbatim, including trailers. Add no cherry-pick footer.
- **Consolidated series** — Write a new subject and body describing the
  result in the fork. List every full Git hash in upstream order, including
  superseded revisions even if no lines survive. Explain what changed
  between revisions and why the final approach was chosen.
  - Set the Git author to the largest contributor. Weigh commit count
    and the size and substance of ported changes, discounting mechanical
    edits and generated diffs.
  - Credit every other author and co-author across the entire series once
    with a `Co-authored-by: Name <email>` trailer using their upstream identity.

## Verify and document

1. Check messages and authorship against upstream. Inspect the diff for
   reintroduced components, especially in Cargo manifests, `Cargo.lock`,
   `xtask` and CI. Run applicable
   [fork checks](../../../.github/workflows/build_checks.yaml).
2. The person performing the sync authors one final commit containing only
   these updates under `docs/upstream-sync/`.
   - Update `README.md` with the upstream target's full hash, link and subject.
   - In `reports/YYYY-MM-DD.md` (sync date), record the full upstream range
     (old exclusive, new inclusive) and map each content commit to its
     upstream hashes. Explain partial ports, which divergences caused
     conflicts, and how and why you resolved them. Include validation results.
     Record skips and changes that cancel out entirely only in the report.
3. Advance `refs/heads/upstream-sync` to the upstream target, including any
   trailing skips. Verify the ref and README agree.
