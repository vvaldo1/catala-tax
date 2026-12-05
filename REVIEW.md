# Review checklist

Go through every item before merging a new or changed rule.

- [ ] **Every number is in a saved source.** Each dollar amount, rate, and
      threshold in the code appears in a file under `sources/`, and the
      code cites that file.
- [ ] **Expected test answers are independent of the code.** Each expected
      value comes from an IRS example or a hand calculation, never from
      running the code and copying its output.
- [ ] **Cross-check against an outside calculator.** Compare results with
      the IRS tax tables or PolicyEngine.
- [ ] **Read each law quote next to its code.** Check that the code
      directly under each quote does what the quote says, no more and no
      less.
- [ ] **Test edge cases.** Include tests at zero, exactly at each
      threshold, and one dollar over each threshold.
