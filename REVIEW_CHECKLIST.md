# Release checklist — private team review

## Available and checked

- Five notebook JSON files with code cells preserved, outputs cleared and execution counts reset.
- Saved aggregate results including the meaning-preservation and correction-harm verification receipts.
- Documentation-only frozen configuration summary.
- No separate restricted data export, private review worksheets, message-level predictions or weights included.

## Before offering a code/data link to the reviewer

1. Obtain the actual executed final test correction notebook from Arwa (the earlier PREPARED copies are not evidence of the executed version).
2. Obtain the final classifier training, final classification evaluation, paired statistics and sensitivity/exclusion code from Raghad Almfarriji. The frozen manifest references Correct_or_Adapt_Final_Analysis.ipynb and Correct_or_Adapt_Final_Analysis (1).ipynb; confirm which files were actually executed and whether additional notebooks are needed.
3. Verify final notebook versions and aggregate output hashes against the existing run receipts. Add the four-intent-exclusion analysis evidence after verification.
4. Review every source cell for embedded private examples, file-sharing references, credentials, private paths and test identifiers. Parameterize environment-specific paths and keep the original frozen artifact copy intact. Review all newly added notebooks similarly. Confirm licensing and team approval before outside access.
5. Validate the run order and dependencies in a clean environment with safe, non-test smoke checks. Do not rerun or replace frozen final metrics for this packaging task.
6. Confirm the destination and intended audience. Share only the reviewed code and authorized aggregate evidence (e.g., an instructor-accessible restricted Drive folder or a team-approved repository). Verify that the recipient can actually access it.
7. Remove the review-candidate warning and update the README to match the verified contents. Add the real code/data access instructions to the manuscript and reviewer response. Do not claim full reproducibility before these checks.

No repository has been published and no Drive permissions have been changed.
