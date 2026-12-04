### Changed

- Updated the project to project-template v0.167.1: `/run-epic` asks once, before its first action, whether to run one pass or run on autopilot, which runs passes back to back until the epic closes or every story left waits on a person, and `mode:pass` or `mode:autopilot` in the request answers up front; a Claude Code cloud session's hourly `/run-epic` check-in runs one pass; and a pull request that a renumber or merge step merged the default branch into lands with a merge commit, else a squash, never by rebasing.
