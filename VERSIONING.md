# Versioning

This SDK is configured with the `manual` versioning policy.

- `manual`: package versions are set explicitly before release.
- `semver`: releases should follow semantic versioning based on API and SDK surface changes.
- `calendar`: releases should use a calendar-derived version chosen by the release workflow or maintainer.

## Branches and releases

This repository follows a three-branch flow, managed by the Scalar platform (through the
Scalar GitHub app) together with the generated workflows (which need only the default
`GITHUB_TOKEN` — no extra token required):

- **`scalar-generated`** — pristine generator output. Pushed by the Scalar platform; do
  not commit here.
- **`scalar-next`** — generated output merged with this repository's custom code. Commit
  your customizations here (directly or via PRs). The Scalar platform merges each
  regeneration into this branch and keeps the release PR up to date; merge conflicts
  arrive as a PR from `scalar-merge-conflict` for you to resolve.
- **Default branch** — seeded from the first generated snapshot, then only ever receives
  released states, each one the merge of a release PR.

Release PRs are opened by the Scalar platform from `scalar-next` against the default
branch — so the PR diff shows the full pending release — and are versioned from
[Conventional Commits](https://www.conventionalcommits.org). When a release PR merges, the
Scalar platform creates the release tag and GitHub Release with the Scalar GitHub app and
merges the version bump and changelog back into `scalar-next`; publishing that GitHub
Release starts the release workflow, which publishes it. Pre-1.0, breaking changes bump the
minor version.

### Choosing an exact version

To release a specific version — `1.0.0`, a hotfix number, anything the commit history would
not have picked — **edit the release PR title** to the version you want:

```text
release: 1.0.0
```

The `Release PR version` check goes pending as soon as you save, because the version in the
title no longer matches the version committed in the PR. The Scalar platform then re-renders
the release PR at your version (changelog, manifest, and every version-bearing file), the
title comes back as `release: 1.0.0`, and the check turns green. **Wait for it to be green
before merging** — merging in between would tag a release whose own files still carry the
old version. The check only turns red if the title is not a full semver version, or if the
re-render has not arrived within 10 minutes.

The git-native equivalent, if you would rather not touch the PR: push an empty commit with a
`Release-As` footer to `scalar-next`. This is exactly what the title edit does for you.

```sh
git commit --allow-empty -m "chore: release 1.0.0" -m "Release-As: 1.0.0"
```

### When a release PR does not merge cleanly

Nothing is ever force-pushed automatically: a release PR that conflicts with the default
branch simply cannot be merged, and GitHub disables its merge button. The two causes have
different fixes:

- **The default branch received direct commits** (for example a hotfix) that are not in
  `scalar-next`. Land those commits on `scalar-next` (merge the default branch into it, or
  cherry-pick), and the refreshed release PR merges cleanly again. Do not force-push —
  that would discard the direct commits.
- **The repository was adopted with pre-existing content**, so the default branch shares
  no history with `scalar-next`. The Scalar platform adds a checkbox to the release PR
  description offering to replace the default branch with this release; checking it
  authorizes the platform to force-push the released state over the old content. This is
  destructive for anything on the default branch that never reached `scalar-next`, which
  is why it requires that explicit opt-in.

### Repository prerequisites

- Branch protection on `scalar-next` and the default branch must allow the Scalar
  platform to push (or be left unprotected); the default branch only ever advances by
  merging release PRs, and `scalar-next` receives each released state back from the
  Scalar platform.
- **If a ruleset restricts creating tags** (a `v*` tag rule with "Restrict creations", for
  example), **add the Scalar GitHub app to that ruleset's bypass list.** The Scalar
  platform creates every release tag with the app, and a ruleset that blocks it holds the
  release back: the release PR stays merged, but no tag, GitHub Release, or publish
  follows. Once the app is allowed through, the platform cuts the release on the next push
  to `scalar-next` or the default branch.
- **The release workflow runs at the release tag.** A GitHub environment the publish job
  uses has to admit `v*` tags: "Protected branches only" never admits a tag, so choose
  "Selected branches and tags" and add a `v*` tag rule. And a published release starts every
  workflow in the tagged commit that runs on `release` or on a tag push, so remove any such
  workflow left over from a previous release setup, or it publishes each release a second
  time.
- **`scalar-next` must not enable "Require linear history."** The Scalar platform merges each
  regeneration into it, and merges a resolved conflict back the same way; the release sync
  adds another merge whenever a release PR is squash- or rebase-merged. That setting rejects
  all of them.
- No Actions settings changes are required: the generated workflows declare their own
  permissions and never create pull requests.
- This package publishes to pub.dev through OIDC, which pub.dev accepts only from a run whose
  ref is the release tag, and from a `workflow_dispatch` or `push` run, never a `release` one.
  Each release therefore has the `publish` job of **`release-please.yml`** dispatch
  **`sdk-release.yml`** at the release tag, and that run publishes. pub.dev enables automated publishing only on a package that already exists, so
  publish the first version by hand with `dart pub publish`. Then, on the package's pub.dev
  Admin tab, enable publishing from GitHub Actions for this repository with the tag pattern
  `v{{version}}`, and tick **Enable publishing from `workflow_dispatch` events**. GitHub
  dispatches only workflows on the repository's default branch, so when releases are cut on
  another branch, `sdk-release.yml` has to be on the default branch as well.
  To re-run a failed publish, run `sdk-release.yml` from the Actions tab at the release tag. If
  the release is configured with a deployment environment, require that environment on pub.dev
  too. The publish runs at the release tag, not at a branch, so the environment has to admit
  `v*` tags: "Protected branches only" never does, so choose "Selected branches and tags" and
  add a `v*` tag rule.

### Recommended, not required

Releases work without this; it closes a window where one can go out at the wrong version.

- **If this repository uses auto-merge, make the `Release PR version` check a required status
  check.** Auto-merge merges as soon as the checks that are *required* go green, with no
  human present — so a check that is not required but still pending at that moment stops
  nothing, which is exactly the window between retitling a release PR and the platform
  re-rendering it.
