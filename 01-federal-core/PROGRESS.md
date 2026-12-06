# Federal core (tax year 2025): progress

## Done (93 tests, all passing)

| Rule | File | Tests |
|---|---|---|
| Standard deduction: basic, § 63(c)(2), (c)(7); aged/blind, § 63(c)(3), (f) | `standard_deduction.catala_en` | 5 + via taxable income |
| Senior deduction, § 151(d)(5)(C), with phase-out | `senior_deduction.catala_en` | via taxable income |
| Taxable income for non-itemizers, § 63(b), floored at zero (Form 1040 line 15) | `taxable_income.catala_en` | 9 |
| Rate tables, § 1(j) / Rev. Proc. 2024-40; IRS Tax Table below $100,000 | `tax_brackets.catala_en` | 28 |
| Stage 2 — AGI, § 62: total income minus educator expenses, HSA, student loan interest | `agi.catala_en` | 15 |
| Child tax credit and credit for other dependents, § 24 (P.L. 119-21), nonrefundable (Schedule 8812 Part I) | `child_tax_credit.catala_en` | 9 |
| Additional child tax credit, refundable, § 24(d), (h)(5), (h)(6): $1,700 per child, 15% of earned income over $2,500 (Schedule 8812 Part II-A) | `child_tax_credit.catala_en` | 9 |
| End-to-end: income and adjustments → AGI → taxable income → tax → tax after credits → additional child tax credit (Form 1040 line 28, earned income = wages) → total tax, payments, refund or amount owed (lines 24, 33, 34, 37) | `federal_income_tax.catala_en` | 18 |

The Tax Table model was checked once against all 16,496 table entries.

The additional child tax credit follows Schedule 8812 rather than a literal
reading of § 24(h)(5) in one case: other dependents together with the income
phase-out (see `child_tax_credit.catala_en` and the test
`TestActcFormNotStatuteOtherDependentsInPhaseOut`).

## Not yet covered

- Additional child tax credit: Part II-B (3 or more qualifying children, Social Security/Medicare taxes, § 24(d)(1)(B)(ii)), so with 3+ children the credit may be too low (never too high) when line 20 is less than line 17; bona fide residents of Puerto Rico; nontaxable combat pay (line 18b); Form 2555 filers (§ 24(d)(3)); earned income other than wages (self-employment, Earned Income Worksheet lines 2–6)
- Credit Limit Worksheet B; who counts as a qualifying child or dependent (counts are inputs); § 24(e)(2), (f), (g)
- Form 1040 payments and credits other than withholding (line 25d), estimated payments (line 26) and the additional child tax credit (line 28): earned income credit (27a), lines 29–31; other taxes (line 23); estimated tax penalty (line 38)
- AGI: other income items separately (only one "other income" number)
- Dependents end to end: § 63(c)(5) standard deduction limit, so the dependent input is not offered there
- AGI adjustments: Schedule 1 lines 12, 14–20, 23, 24; HSA partial-year, Medicare, married split, spouse's HSA
- Modified AGI exclusions (§§ 911, 931, 933) for all phase-outs
- Itemized deductions (§ 63(a)); other § 63(b) deductions
- Capital gains rates, kiddie tax, other credits (Schedule 3), other taxes (Schedule 2); years other than 2025

## Next

The other federal items FAFSA uses.
