# Renovate: rules for dependency PRs

Applies to this repository. Read it before merging a Renovate PR; it applies
to people and AI agents alike. The configuration is
[`.github/renovate.json`](../.github/renovate.json).

> [!NOTE]
> A merge to `main` builds and pushes the `edge` image to GHCR
> ([`deploy.yaml`](../.github/workflows/deploy.yaml)). Users of the stable
> channel only get a change once a release is published, which also notifies
> the [apps repository](https://github.com/NRE-Com-Net/hassio-addons).

## Tiers

| Tier | Updates                                                                                                                            | Who merges          | Condition                       |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------- | ------------------------------- |
| A    | add-on base image minor/patch, Alpine packages (repology)                                                                          | Renovate            | CI green                        |
| B    | Python packages in `requirements.txt`, GitHub Actions, base image majors without manual steps                                      | Claude or the owner | CI green, checklist below       |
| C    | breaking changes that need manual work, changed add-on options or permissions, security-relevant default changes, anything unclear | the owner           | Claude prepares the PR and asks |

The repository has no tests: CI only lints and builds the image. Majors are
therefore merged only after the owner's go.

## Checklist for tier B

1. CI is green (lint jobs, `dependency-review`, image build). The ruleset does
   not require these checks, so check by hand.
2. The diff only touches the version that Renovate bumped. Anything else is a
   warning sign.
3. Read the release notes between the old and the new version: breaking
   changes, removed APIs, changed Python or Alpine requirements, security
   notes.
4. For `paho-mqtt` and `requests`: check that the add-on code in
   `snapmaker-monitor/rootfs` does not use an API that changed.
5. Squash-merge with the Renovate title.
6. In doubt: do not merge, ask the owner.

## Red CI

Find the cause and fix it on the Renovate branch. Never skip or disable a
check. Merge `main` into the branch on conflicts; never rewrite history.

## Known limits

- No tests: a green CI proves the image builds and lints, not that the add-on
  works with a real printer.
- The ruleset requires a pull request but no status checks, so a red PR can be
  merged by hand.
- Auto-merge is disabled in the repository settings; Renovate merges tier A
  itself once CI is green.
- The Alpine package pins are tied to `alpine_3_24` in the repology
  datasource. When the base image moves to a new Alpine release, that name has
  to be updated by hand.
