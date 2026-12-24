# Auto-merge rules: formbricks-patched

An automated merge check reads this file from the base branch of a pull request. The check runs in
shadow mode: it reports whether it would merge a pull request or hand it to a maintainer, and it
merges nothing.

**No pull request in this repo can pass. A maintainer reviews and merges every one.**

## Why

- Every push to main runs `.github/workflows/publish.yaml`, which builds the image and pushes it to
  `ghcr.io/queso/formbricks-patched`. The workflow has no path filter, so a README edit publishes
  too.
- The push reuses the version tag set in the workflow (`TAG`). A merge that does not change `TAG`
  replaces the image behind a tag that people may already run.
- The workflow does not run on pull requests. Its image tests (Node version, `sharp`, `lightningcss`,
  a Brotli round trip) run after the merge, just before the push.

## What has to exist before this changes

A check that builds the image and runs those tests on every pull request, without pushing. The
check would then be listed in `required_checks`. A path filter on the publish job would also let
docs merge without publishing an image.

The values below refuse every pull request three ways: by size, by `allow_paths` and by
`deny_paths`. An empty `required_checks` list alone would refuse nothing.

```yaml
max_changed_lines: 0  # any change is over the limit
max_changed_files: 0  # any file is over the limit
required_checks: []  # no check runs on pull requests here
allow_paths: []  # nothing is allowed
deny_paths:
  - "**"  # everything needs a maintainer
deny_kinds:
  - new_or_bumped_dependency  # any package manifest or lockfile change
  - test_deleted_skipped_or_loosened  # deleted test, added skip or only, or fewer assertion lines
  - expected_value_edited  # a removed or edited assertion line in a test file
  - route_action_added_or_changed  # this repo has no routes, so the default pattern applies
  - missing_issue_reference  # the body must say Refs #n to an issue labelled agent
```
