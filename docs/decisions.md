# Decisions

These were made in the releases named and are recorded here from the [changelog](../CHANGELOG.md).

- **ADR-001: the logic is kept out of Fusion (1.0.0).** It can then be tested on any machine. The cost is an adapter that only a stub can test outside Fusion.
- **ADR-002: one open per document (1.0.0).** Only the latest version is exported, because opening every version can turn a few hundred designs into a job of several days.
- **ADR-003: a written file is trusted over Fusion's answer (1.2.2).** When Fusion reports failure but a valid file that is not empty exists, the export counts as done and the log says so. When it reports success and no file exists, the export counts as failed.
- **ADR-004: archives are always saved as `.f3d` (1.2.2).** Fusion writes the same archive whatever name it is given.
- **ADR-005: a pull request runs the tests once; a release runs them everywhere (2026-12-29).** Every system and Python version is tested when a version is tagged, or by hand before that. The cost is that a fault on macOS or Windows alone is found at release time, not on the pull request.
