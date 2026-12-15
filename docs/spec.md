# Specification

The behaviour the tests hold. Settings and their defaults are in the [README](../README.md#the-settings-dialog).

- S1. Each document is opened at most once in a run, at its latest version.
- S2. A document is sorted by the first rule that matches, in the order the [README](../README.md#how-imported-is-decided) gives.
- S3. A finished document is skipped on the next run with the same output folder. A failed or partial one is tried again, and so is one with a new version.
- S4. Two documents with the same name in the same folder get different file names.
- S5. Every document gets a row in `inventory.csv` with its outputs, any errors and the reason for its sorting.
- S6. An export counts as done only when its file exists and is not empty.
