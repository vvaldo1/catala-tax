# catala-tax

2025 U.S. federal individual income tax rules, written in
[Catala](https://catala-lang.org/), a programming language for law. Each
rule is placed directly under the text of the law or IRS document it
encodes (statute, revenue procedure, form, or instructions), with a citation
to a copy of that source saved in this repository, so that every line of
code can be checked against the law next to it.

## Status

Stage 1 (federal core) covers adjusted gross income (wages, interest,
dividends, other income, and three adjustments), the standard deduction
(including the additional amounts for age 65+ and blindness), the senior
deduction, taxable income for non-itemizers, income tax using the IRS Tax
Table and rate tables, the child tax credit and credit for other
dependents, the refundable additional child tax credit (Schedule 8812 Part
II-A), and total tax, payments, and the refund or amount owed on Form 1040.
See [01-federal-core/PROGRESS.md](01-federal-core/PROGRESS.md) for details,
test counts, and what is not covered yet.

## How to run

Requires [opam](https://opam.ocaml.org/doc/Install.html), the OCaml package
manager. The code was written for Catala 1.3.2.

```sh
opam install catala
eval $(opam env)
clerk test
```

`clerk test` builds the modules and runs every test in the repository.

## Folder layout

```
01-federal-core/          Stage 1: federal income tax, tax year 2025
  *.catala_en             Rules, each under the law it encodes
  tests/                  Tests with expected answers
  sources/2025/           Saved copies of the cited sources
  PROGRESS.md
02-arizona/               Stage: Arizona income tax (not started)
03-mcp-server/            Stage: MCP server for the calculations (not started)
REVIEW.md                 Review checklist for new or changed rules
clerk.toml                Catala build configuration
```

## How tests get their expected answers

Expected answers never come from running the code. Each one comes from
either:

- the IRS 2025 Tax Table (`sources/2025/p1040-2025.pdf`), with the table
  row quoted in the test, or
- a hand calculation from the cited source, with the arithmetic written in
  the test.

See [REVIEW.md](REVIEW.md) for the full checklist.

## Disclaimer

This project is not tax advice or legal advice. It covers only part of the
tax rules, may contain errors, and must not be relied on to prepare a tax
return or make financial decisions. Consult the official IRS publications or
a qualified professional.

## License

[GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0).
