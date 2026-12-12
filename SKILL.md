---
name: freehand-bugfix
description: "For software bug fixes: reproduce with a failing regression test, diagnose from test logs, and verify the fix."
---

# Freehand Bugfix

Follow this red-green loop for bug fixes.

## Red first

Inspect the relevant code and tests. Write the smallest regression test for the expected behavior and run it before changing production code. Proceed only when it fails because of the bug; fix the test or setup if it fails for another reason.

## Read the logs

Add actionable logging on the affected code path, following project conventions. Run the failing test and inspect its logs. If the cause is unclear, add precise context and rerun until the logs explain the failure. Keep useful diagnostics; omit secrets and temporary noise.

## Fix and go green

Use the test and logs to make the smallest supported fix. Rerun the same test and confirm it passes; inspect the new logs and run relevant tests. Report the reproduction, fix, and checks. If the test cannot run, say the fix is unverified.
