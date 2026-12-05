# Stage 1 — Federal core (tax year 2025): progress

## Done (51 tests, all passing)

| Rule | File | Tests |
|---|---|---|
| Basic standard deduction, § 63(c)(2), (c)(7) | `standard_deduction.catala_en` | 5 |
| Additional standard deduction for aged/blind, § 63(c)(3), (f) | `standard_deduction.catala_en` | via taxable income |
| Senior deduction, § 151(d)(5)(C), with phase-out | `senior_deduction.catala_en` | via taxable income |
| Taxable income for non-itemizers, § 63(b), floored at zero (Form 1040 line 15) | `taxable_income.catala_en` | 9 |
| Rate tables, § 1(j) / Rev. Proc. 2024-40; IRS Tax Table below $100,000 | `tax_brackets.catala_en` | 28 |
| End-to-end: filing status + AGI → taxable income → tax | `federal_income_tax.catala_en` | 9 |

The Tax Table model was also checked once against every row and filing
status column of the 2025 Tax Table (16,496 checks, no mismatches).

## Not covered yet

- Computing AGI itself (§ 62); AGI is an input
- Itemized deductions (§ 63(a)); dependents' standard deduction (§ 63(c)(5))
- Other § 63(b) deductions: § 199A, tips, overtime, car loan interest, etc.
- Capital gains rates, kiddie tax, credits, other taxes
- Spouse's aged/blind amounts on a separate return; modified AGI exclusions
- Any tax year other than 2025

## Next

Stage 2: the federal items FAFSA uses, starting with AGI.
