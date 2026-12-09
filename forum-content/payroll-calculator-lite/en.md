# How do you calculate payroll without a spreadsheet full of fragile formulas? A zero-dependency Python approach

Every small team I know has the same monthly ritual: open the inherited payroll spreadsheet, change a few numbers, and hope nobody edited a formula last month. The painful part is not the arithmetic — it is the audit trail. When an employee asks "why is my tax 200 higher this month?", you end up re-checking the whole sheet cell by cell.

payroll-calculator-lite is my attempt to extract that logic into a small, testable, zero-dependency Python package (Python 3.11+, MIT). It covers pay composition, overtime, social insurance and housing fund contributions, payslip generation, and monthly summaries. All money math uses Decimal rounded to cents, so you do not get float drift.

One scope note up front: the income tax module implements **China-specific** monthly withholding brackets (3%–45% with quick deductions) as a single-month estimation. It is not a tax filing tool: it does not implement cumulative withholding across months, annual settlement, or filing logic. Social insurance defaults are examples; configure them to your local policy before real payroll. If you are outside China, the generic parts — pay composition, overtime multipliers, configurable contribution rates, payslips, summaries — still apply; treat the tax brackets as a replaceable policy table.

## Get running in 3 steps

Step 1 — clone and run the demo (no third-party dependencies):

```bash
git clone https://github.com/xx6708603-sys/payroll-calculator-lite
cd payroll-calculator-lite
PYTHONPATH=src python3 examples/demo.py
```

Step 2 — read the output. The demo builds a 4-person, 2-department payroll for 2026-12. One employee has overtime (75 CNY/h, 6 weekday hours, 4 weekend hours) and a 1000 CNY special additional deduction; another has a 300 CNY absence deduction. Real output from my run:

```text
=== 文本工资条（张三） ===
工资条 2026-12
============================================
员工: 张三 (E001)  部门: 研发部
--------------------------------------------
收入
  基本工资: 15000.00
  加班费: 1275.00
  奖金: 3000.00
  津贴补贴: 800.00
  应发工资: 20075.00
  其他扣款: 0.00
  应发合计: 20075.00
个人扣除
  养老保险(个人): 1606.00
  医疗保险(个人): 401.50
  失业保险(个人): 100.38
  住房公积金(个人): 1405.25
  社保公积金个人合计: 3513.13
  应纳税所得额: 10561.87
  个人所得税(10%): 846.19
--------------------------------------------
实发工资: 15715.68
单位社保公积金合计: 6323.63
单位用工成本: 26398.63
注: 本工资条为测算结果，个税按月度测算口径、社保比例以当地政策为准，非税务申报凭证。

=== 月度薪资汇总 ===
范围              人数          应发合计          实发合计        个税合计        人均实发          用工成本
------------------------------------------------------------------------------------
研发部              2      34075.00      26820.68     1291.19    13410.34      44808.63
运营部              2      16600.00      13584.14      110.86     6792.07      21829.00
ALL              4      50675.00      40404.82     1402.05    10101.21      66637.63
```

(The payslip labels are Chinese because the demo data is Chinese; the API itself is language-agnostic.)

Step 3 — plug in your own data:

```python
from payroll_calculator_lite import (
    EmployeePayInput, calculate_overtime_pay, calculate_payroll,
    generate_text_payslip, summarize_payroll, format_summary_text,
)

overtime = calculate_overtime_pay(75, weekday_hours=6, weekend_hours=4)
result = calculate_payroll(
    EmployeePayInput(
        employee_id="E001", name="张三", department="研发部",
        base_salary=15000, overtime_pay=overtime, bonus=3000,
        allowances=800, special_additional_deductions=1000,
    ),
    month="2026-12",
)
print(generate_text_payslip(result))
print(format_summary_text(summarize_payroll([result])))
```

## Core features

Pay composition is base salary + overtime + bonus + allowances − other deductions = gross. Overtime uses 150% / 200% / 300% multipliers for weekday, weekend, and holiday hours (configurable). In the demo: 75 × (6×1.5 + 4×2) = 1275, matching the output.

The China-specific tax part applies the monthly comprehensive-income withholding table (3%–45%, with quick deductions) to taxable income = gross − personal social insurance and housing fund − 5000 basic deduction − special additional deductions. The first employee lands in the 10% bracket (taxable 10561.87, tax 846.19); the Markdown payslip in the demo shows another employee at 3% (taxable 2672.50, tax 80.18, net 7592.32). Again: single-month estimation only, not filing.

Social contributions are fully configurable: personal and employer rates for pension, medical, unemployment, and housing fund, plus contribution base floors and caps (housing fund can have its own cap). Shipped example defaults: personal pension 8%, medical 2%, unemployment 0.5%, housing 7%; employer 16% / 8% / 0.5% / 7%; base floor 4000, cap 30000. Override per city:

```python
from decimal import Decimal
from payroll_calculator_lite import SocialConfig, calculate_payroll, EmployeePayInput

config = SocialConfig(
    housing_personal=Decimal("0.12"), housing_employer=Decimal("0.12"),
    min_base=Decimal("4494"), max_base=Decimal("22470"),  # examples; use local policy
)
result = calculate_payroll(
    EmployeePayInput(employee_id="E001", name="张三", department="研发部", base_salary=15000),
    social_config=config,
)
```

Payslips come in plain text (good for email) and Markdown (good for docs). The monthly summary rolls up headcount, gross, net, tax, average net, and employer cost per department and overall — handy when leadership asks what payroll actually cost this month.

## Benchmarks (measured locally)

The repo has no benchmarks directory, so these are local measurements on my machine: the 4-person demo completes in 0.381s wall time; calculating and summarizing 1000 employees takes 0.1011s (0.0868s on a repeat run), so roughly 0.09–0.10s per 1000 people; the full test suite (43 tests) passes in 0.290s. The tests include randomized cross-checks: tax against an independent bracket-by-bracket brute-force implementation over 500 random taxable incomes, social contributions against hand formulas, and summaries against brute-force sums, all with fixed seeds.

## Common pitfalls

1. Treating the estimate as a filing. Single-month estimation diverges from cumulative withholding mid-year. Use this to plan and double-check, then file through official channels.
2. Shipping the example social rates. Contribution bases (whether bonuses count) and caps vary by city. Configure SocialConfig to local policy first.
3. Assuming deduction eligibility. The tool accepts a special-additional-deduction amount; whether an employee qualifies is a policy question outside its scope.
4. Double-counting time-off-in-lieu. If overtime is compensated with leave, adjust multipliers or pass precomputed overtime pay instead of counting both.
5. Expecting year-end bonus tax treatment. Separate taxation of annual bonuses is on the roadmap, not implemented yet.

A note on embedding it: because the package has no dependencies and every calculation is a pure function over dataclasses, it drops cleanly into an existing HR or finance script. Feed it rows from your attendance export, collect PayrollResult objects, and render payslips in the format each channel wants — text for email, Markdown for a shared doc. If your rates change mid-year, change the SocialConfig in one place and re-run; there is no formula hiding in a cell somewhere waiting to drift.

## Wrap-up

Code: https://github.com/xx6708603-sys/payroll-calculator-lite — MIT, zero dependencies, runs straight from a clone. If you need this wired into attendance data, batch payroll runs, or payslip distribution as a custom automation, you can find me on Fiverr as dishaodev; tell me your city policy and what your current spreadsheet looks like.
