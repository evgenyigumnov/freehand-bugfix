---
name: freehand-bugfix
description: Reproduce and fix software bugs with a failing regression test first, then use test-run logs to identify and verify the cause.
---

# Freehand Bugfix

Use this skill when diagnosing or fixing a software bug.

## 1. Reproduce the bug before changing production code

- Inspect the relevant implementation and existing tests to understand the reported behavior.
- Add the smallest regression test that captures the incorrect behavior and the expected result.
- Run that test before editing production code. Confirm that it fails because of the reported bug, rather than because of a broken test setup or an unrelated failure.
- If it passes or fails for another reason, refine the test or investigate the setup. Do not start the production fix until the test reliably demonstrates the bug.

## 2. Use logs to find and verify the cause

- Add useful logging on the code path involved in the bug, following the project's logging conventions. Include the relevant decisions and state needed to understand what happened; do not log secrets or unnecessary sensitive data.
- Run the failing regression test and read its logs as well as its assertion output.
- If the logs do not make the cause clear, add more specific logging around the suspected path and run the test again. Repeat until the logs explain the failure well enough to guide the fix.
- Keep logging that is useful for diagnosing this class of failure. Remove temporary, redundant instrumentation when it is no longer needed, while retaining actionable diagnostics.

## 3. Fix and confirm

- Use the failing test and logs as evidence for the cause, then make the smallest appropriate production change.
- Run the same regression test again and confirm it now passes. Run relevant neighboring tests or the broader suite when appropriate.
- Read the logs after the passing run too. Check that they are consistent with the corrected behavior and contain enough context for future diagnosis.
- Report which test first reproduced the bug, what changed, and which checks passed. If the reproduction or post-fix test cannot be run, state that clearly and do not claim the bug is verified as fixed.
