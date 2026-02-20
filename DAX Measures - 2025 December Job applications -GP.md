Interview Count = 
CALCULATE(
    COUNTROWS('2025'),
    '2025'[Stage] = "interveiwing"
)

Interview Rate % = 
DIVIDE(
    [Interview Count],
    [Total Applications],
    0
) * 100

Total Applications = 
COUNTROWS('2025')

Avg Salary Midpoint (Annual Roles) = 
AVERAGEX(
    FILTER(
        '2025p2',
        '2025p2'[Salary Type] = "Year"
            && NOT ISBLANK('2025p2'[Salary Min])
            && NOT ISBLANK('2025p2'[Salary Max])
    ),
    DIVIDE(
        '2025p2'[Salary Min] + '2025p2'[Salary Max],
        2
    )
)