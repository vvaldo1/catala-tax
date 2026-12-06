# Federal core (tax year 2025): progress

## Done (69 tests, all passing)

| Rule | File | Tests |
|---|---|---|
| Standard deduction: basic, § 63(c)(2), (c)(7); aged/blind, § 63(c)(3), (f) | `standard_deduction.catala_en` | 5 + via taxable income |
| Senior deduction, § 151(d)(5)(C), with phase-out | `senior_deduction.catala_en` | via taxable income |
| Taxable income for non-itemizers, § 63(b), floored at zero (Form 1040 line 15) | `taxable_income.catala_en` | 9 |
| Rate tables, § 1(j) / Rev. Proc. 2024-40; IRS Tax Table below $100,000 | `tax_brackets.catala_en` | 28 |
| Stage 2 — AGI, § 62: total income minus educator expenses, HSA, student loan interest | `agi.catala_en` | 15 |
| End-to-end: filing status + income and adjustments → AGI → taxable income → tax | `federal_income_tax.catala_en` | 12 |

The Tax Table model was checked once against all 16,496 table entries.

## Not yet covered

- AGI: other income items separately (only one "other income" number)
- Dependents end to end: § 63(c)(5) standard deduction limit, so the dependent input is not offered there
- AGI adjustments: Schedule 1 lines 12, 14–20 (reservists/artists, moving, SE tax, SEP/SIMPLE, SE health insurance, early withdrawal, alimony, IRA), 23 (Archer MSA), 24 (other)
- HSA: partial-year months, Medicare months, married family split (§ 223(b)(5)), Archer MSA, IRA transfers, spouse's HSA
- Modified AGI exclusions (§§ 911, 931, 933)
- Itemized deductions (§ 63(a)); dependents' standard deduction (§ 63(c)(5)); other § 63(b) deductions
- Capital gains rates, kiddie tax, credits, other taxes; years other than 2025

## Next

Stage 2: the other federal items FAFSA uses.
