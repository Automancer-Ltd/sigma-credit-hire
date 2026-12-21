---
name: verify-sigma
description: >-
  Prove a Sigma Credit Hire site change works in a real browser, before merge and on production after. Use after any
  edit to the page, its styles or images.
---

# Verify the Sigma site

- Before merge: `scripts/check`. It serves the checkout, fails on WCAG 2.2 A/AA violations and on broken visitor
  journeys, and saves screenshots when `SHOT_DIR` names a folder.
- After merge: `scripts/verify-live`. It waits for `https://sigmacredithire.co.uk/revision.json` to show the merged commit, then
  runs the same check on the live page, and exits non-zero if the commit is not live in 5 minutes.
