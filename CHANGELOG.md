# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- `AssemblyVersion` stays `1.0.1.0`, the published 1.0.1's, for the rest of the 1.x releases and moves only with the major version from 2.0.0 on, so a minor or patch upgrade is a drop-in replacement; `FileVersion` and `InformationalVersion` keep the exact version ([#25](https://github.com/NCodeGroup/Extensions.DataProtection/issues/25)).
- The public API is unchanged and now tracked in `PublicAPI.Shipped.txt`; no library behavior changed.
- Updated the project to project-template v0.145.1, which records the contribution policy, curated: issues and discussion are welcome, and code is by invitation while the design settles ([#25](https://github.com/NCodeGroup/Extensions.DataProtection/issues/25)).
- Updated the project to project-template v0.153.0: a dev container (`.devcontainer/`) opens a GitHub Codespace or VS Code with PowerShell 7 and the .NET SDK; CI checks every relative Markdown link and fails a pull request that adds a vulnerable dependency; a weekly merge-gate check runs; the package readme opens with the template's header block and `README.md`'s `## Project` list with the template's block; `AGENTS.md`'s Landing section names `merge: person`; and CodeQL leaves the template's `.template/` scripts out of its JavaScript analysis.
- Updated the project to project-template v0.154.1: a template update ends with the `tools/Set-RepositoryBaseline.ps1 -Repo NCodeGroup/Extensions.DataProtection` command that brings the repository's GitHub settings up to the new version from its answers, `AGENTS.md` and workflows; CI's Markdown checks skip files under a `vendor/` folder; `docs/api-compatibility.md` says a pre-release library sets no package validation baseline; `README.md`'s `## Project` list links `CHANGELOG.md`; and the template's files wrap their comments at 120 columns ([#37](https://github.com/NCodeGroup/Extensions.DataProtection/issues/37)).
- Updated the project to project-template v0.154.5: the template's update, adoption and new-project scripts keep Copier's clone of the template in a folder of each run's own, so runs at once on one PC no longer fail; `/run-feedback` and `/run-issues` recommend the merge when a pull request's first review has no finding; `.template/Get-PlanState.ps1` reads a pull request merged after Update branch as landed; `/plan-template-update`'s trial prints the notes the update prints, the baseline command included; and `.github/workflows/codeql.yml` carries the template's comment on why CodeQL counts JavaScript only outside dot-folders.
- Updated the project to project-template v0.156.0: `/run-epic #<number>` takes an epic from open to closed, one pass per run, advancing each story by at most one action and keeping one status comment on the epic; `/run-issues`, `/run-issues-all-in` and `/run-feedback` open their merge recommendation with `Autopilot: ready to merge at <head commit>.`; and `/plan-template-update` judges the open follow-up issues against the update, while `/ship-plan`'s follow-up check looks at every open follow-up when a branch changes the template version, so the update's pull request closes each one it completes.
- Updated the project to project-template v0.158.0: Stop the Line leaves Dependabot's update jobs out of the runs on the default branch's newest commit, so a failed one no longer holds back a merge recommendation; `/plan-template-update` takes the hunk an open follow-up asks for in a project-owned file once the reason an earlier update deferred it has passed; `/run-epic <owner/repo>#<number>` runs an epic from another repository across the repositories its Repositories callout names and holds a story until its blocker's release is published; and `AGENTS.md`'s Landing section says that `tag-release.yml` also starts `publish-image.yml` where a project builds a container image, which this library doesn't.
- Updated the project to project-template v0.162.0: `code-review-auto-merge.yml` turns on auto-merge for an NCode Review pin bump only where the rules of the branch it merges into require a status check, and otherwise leaves the pull request for a person; a Claude Code cloud session's clone runs `.githooks/pre-push`, set up by `.claude/hooks/ensure-githooks.sh`; Stop the Line counts a push workflow that never ran on a merge commit within two hours as failed; a dependent issue that waits on a release starts once that release is published, with a `Take <repository> <version>` step; and `.github/workflows/codeql.yml` carries the template's comment that names `tag-release.yml`'s policy job among the four visibility steps kept the same.
- Package versions come from `version.json` through Nerdbank.GitVersioning, and each pack is validated against the published 1.0.1 package ([#25](https://github.com/NCodeGroup/Extensions.DataProtection/issues/25)).
- The package has its own readme, and its description and tags reach nuget.org again ([#25](https://github.com/NCodeGroup/Extensions.DataProtection/issues/25)).
- The NCode Review workflow drops ADR-0009's cooldown exception comment on its v1.7.0 pin, which has aged past the three-day cooldown; the pin is unchanged ([#31](https://github.com/NCodeGroup/Extensions.DataProtection/issues/31)).
- Updated the project to project-template v0.165.0: each plan writes its changelog entries to a file of its own in `changelog.d/`, which `.template/Publish-Release.ps1 -Fold` later writes into `CHANGELOG.md`, so plans that run at the same time don't conflict on the changelog; `AGENTS.md`'s Landing section says that a workflow whose `push` trigger takes a merge commit and that has no run on it two hours after the commit landed stops the line, as a failed run does; `.github/workflows/codeql.yml` skips its jobs in a merge queue, where the push run analyzes the same merge commit; and `tag-release.yml` fails, naming the exit code, when its lookup of the commit to tag fails.
- Updated the project to project-template v0.166.0: `.template/Publish-Release.ps1 -Notes <version> -OutFile <file>` writes a version's release notes from the changelog and the entry files in `changelog.d/`, for a release made by hand; under `release: none`, `-Fold` also writes each entry file no release published into the changelog's `## [Unreleased]`, as this update does for the v0.165.0 update's entry; `changelog.d/README.md` says how to make a release by hand; and the comments above the visibility step in `scorecard.yml`, `dependency-review.yml` and `tag-release.yml` name the template's `codeql.yml` for its languages job.

## [1.0.1] - 2026-01-22

### Fixed

- XML documentation.

## [1.0.0] - 2026-01-22

### Added

- Initial release.

[Unreleased]: https://github.com/NCodeGroup/Extensions.DataProtection/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/NCodeGroup/Extensions.DataProtection/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/NCodeGroup/Extensions.DataProtection/releases/tag/v1.0.0
