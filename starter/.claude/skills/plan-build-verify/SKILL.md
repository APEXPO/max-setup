---
name: plan-build-verify
description: Build a feature in four steps with proof. Use when adding or changing something a visitor will use. Skip for questions and small text edits.
---

1. Plan. Write `PLAN.md`: the goal in one sentence, then 3 to 6 checks a visitor could confirm. Each check is true or false.
2. Test first. Turn the checks into tests and run them. They must fail now; if one passes, it proves nothing yet.
3. Build the smallest thing that makes the tests pass. Run the tests again and fix the code, not the tests.
4. Verify. Go through `PLAN.md` line by line and write next to each check: passed, with the evidence, or not checked, with the reason.
