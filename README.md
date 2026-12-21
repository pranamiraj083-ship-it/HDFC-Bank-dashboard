# HDFC Bank Performance Dashboard (Power BI)

A three-page interactive Power BI report that analyses **deposits against targets**, the **loan portfolio** and **branch performance** for 500 branches, covering 1 January 2023 to 31 December 2025.

> This is a learning and portfolio project. It is not affiliated with or endorsed by HDFC Bank, and its figures should not be read as the bank's actual results.

# project link 
- Large project file (Google Drive): [Download](https://drive.google.com/file/d/1pc8NhkboI20yOIOC7awlXCfYKKwjzLsD/view?usp=sharing)

## Contents

- [Business questions](#business-questions)
- [Tools used](#tools-used)
- [What I did](#what-i-did)
- [Dataset](#dataset)
- [Data model](#data-model)
- [DAX measures](#dax-measures)
- [Report pages](#report-pages)
- [Key findings](#key-findings)
- [Known limitations and next steps](#known-limitations-and-next-steps)
- [How to run](#how-to-run)

## Business questions

- How do deposits compare with branch targets, and how do they change over time?
- How is the loan book split across loan products, and how much EMI is collected?
- Which branches, zones, regions and cities perform best?
- Which transaction types do customers use?

## Tools used

| Tool | Purpose |
|---|---|
| Power BI Desktop | Data model and report design |
| Power Query (M) | Loading CSV files, promoting headers, setting data types |
| DAX | KPIs, ranking and time comparison |
| CSV | Source data |

## What I did

1. Imported the dimension and fact CSV files into Power BI with Power Query.
2. Promoted headers and set a data type for each column.
3. Built a star-style model linking the fact and target tables to the date, branch and product dimensions.
4. Wrote DAX measures for deposits, targets, loans, EMI collection, transactions and branch ranking, with several shown in crore (1 crore = 10,000,000).
5. Designed three report pages with KPI cards, slicers, charts, maps, matrix tables and insight text.
6. Added a side menu with page navigation buttons, icons, a bank logo header and a dynamic "Data as on" label.

## Dataset

| File | Rows | Columns | Description |
|---|---:|---|---|
| `FactTransactions.csv` | 500,000 | TransactionID, DateKey, AccountID, BranchID, ProductCode, TransactionType, Amount | Seven types: ATM, Deposit, EMI, NEFT, RTGS, UPI, Withdrawal |
| `FactLoanRepayments.csv` | 150,000 | RepaymentID, DateKey, AccountID, BranchID, ProductCode, EMIAmount, OutstandingBalance | Repayments on five loan products |
| `BranchDepositTargets.csv` | 18,000 | BranchID, Year, Month, DepositTarget | Monthly target per branch |
| `DimAccount.csv` | 100,000 | AccountID, BranchID, ProductCode, CustomerName | Account master |
| `DimBranch.csv` | 500 | BranchID, BranchName, City, Zone, Region | Branches in 8 cities |
| `DimDate.csv` | 1,096 | DateKey, Date, Year, Quarter, Month, MonthName | Calendar for 2023–2025 |
| `DimProduct.csv` | 10 | ProductCode, ProductName | Deposit, loan and card products |

The CSV files have no missing values and no fully duplicated rows.

## Data model

| From (many) | To (one) | Key |
|---|---|---|
| FactTransactions | DimDate, DimBranch, DimProduct | DateKey, BranchID, ProductCode |
| FactLoanRepayments | DimDate, DimBranch, DimProduct | DateKey, BranchID, ProductCode |
| BranchDepositTargets | DimBranch | BranchID |
| DimAccount | DimBranch, DimProduct | BranchID, ProductCode |
| FactTransactions, FactLoanRepayments | DimAccount | AccountID (inactive) |

The model also contains a second account table (`DimAccount - Copy`) and Power BI's automatic date tables.

## DAX measures

### Deposits and targets

```DAX
Total Deposits =
CALCULATE ( SUM ( FactTransactions[Amount] ), FactTransactions[TransactionType] = "Deposit" )

Total Deposit Target = SUM ( BranchDepositTargets[DepositTarget] )

Deposit Achievement % = DIVIDE ( [Total Deposits], [Total Deposit Target], 0 )

Deposit Variance = [Total Deposits] - [Total Deposit Target]

total_deposits(cr) = DIVIDE ( [Total Deposits], 10000000 )

depositstarger(cr) = DIVIDE ( [Total Deposit Target], 10000000 )

deposits ly =
CALCULATE ( [Total Deposits], REMOVEFILTERS ( DimDate ), DimDate[Year] = MAX ( DimDate[Year] ) - 1 )

yoy deposits growth % = DIVIDE ( [Total Deposits] - [deposits ly], [deposits ly], 0 )
```

### Loans

```DAX
total loan book(cr) = DIVIDE ( SUM ( FactLoanRepayments[OutstandingBalance] ), 10000000 )

Total EMI Collection = SUM ( FactLoanRepayments[EMIAmount] )

Total EMI Collection Cr = DIVIDE ( [Total EMI Collection], 10000000 )

Active Loans = DISTINCTCOUNT ( FactLoanRepayments[AccountID] )

total repayments = DISTINCTCOUNT ( FactLoanRepayments[RepaymentID] )
```

### Branches and transactions

```DAX
total branch id = DISTINCTCOUNT ( DimBranch[BranchID] )

total transactions = DISTINCTCOUNT ( FactTransactions[TransactionID] )

Average Transaction Value =
DIVIDE ( SUM ( FactTransactions[Amount] ), COUNT ( FactTransactions[TransactionID] ), 0 )

Best Performing Branch =
VAR BestBranch =
    TOPN ( 1, ALLSELECTED ( DimBranch[BranchName] ), [Deposit Achievement %], DESC )
RETURN
    CONCATENATEX ( BestBranch, DimBranch[BranchName], ", " )

Branch Rank =
RANKX ( ALLSELECTED ( DimBranch[BranchName] ), [Deposit Achievement %], , DESC, DENSE )

Data As On = "Data as on: " & FORMAT ( MAX ( DimDate[Date] ), "dd MMM yyyy" )
```

## Report pages

### 1. Deposits vs Targets

![Deposits vs Targets dashboard](screen_shots/deposits-vs-target.png)

- **KPI cards:** total deposits, deposit target, achievement %, year-on-year growth %.
- **Slicers:** financial year, quarter, month, region, branch, product, zone.
- **Visuals:** monthly deposits vs target (clustered columns), deposit trend (line), deposits by product (donut), zone-to-branch performance matrix, city map and key insight text.

### 2. Loan Portfolio

![Loan Portfolio dashboard](screen_shots/loan-portfolio.png)

- **KPI cards:** total loan book, active loans, EMI collection, total repayments.
- **Slicers:** zone, region, quarter, product, branch, year.
- **Visuals:** loan book by product (treemap, bar, donut), EMI and repayment trend (line), city map, branch matrix and key insight text.

### 3. Branch Performance

![Branch Performance dashboard](screen_shots/branch-performance.png)

- **KPI cards:** total branches, average transaction value, total transactions, best performing branch.
- **Slicers:** year, region, zone, city, quarter, branch.
- **Visuals:** deposits vs loan book by region (columns), deposits by zone and city (bar), transaction trend (line), transaction type split (donut), region-to-branch ranking matrix, map and key insight text.

## Key findings

Figures are for 2023–2025 with no slicers applied.

| Area | Finding |
|---|---|
| Deposits | ₹1,777.43 crore against a target of about ₹49,321 crore (3.60% achievement) |
| Yearly deposits | 2023: ₹587.06 cr, 2024: ₹599.06 cr (+2.04%), 2025: ₹591.32 cr (−1.29%) |
| Deposit products | Personal Loan has the highest share at about 10.27%; the ten products are close to each other |
| Loan records | Business Loan (about ₹7,557 cr) is highest and Personal Loan (about ₹7,474 cr) lowest |
| EMI | ₹382.67 crore collected across 150,000 repayments from 77,775 accounts |
| Transactions | 500,000 transactions, average value about ₹2.50 lakh, spread almost evenly across seven types |
| Best branch | HDFC Branch 429, with 5.55% target achievement |

## Known limitations and next steps

- **Year-on-year card:** with no year selected it shows 196.71%, because it compares three years of deposits with 2024 alone. The 2025 vs 2024 change is −1.29%.
- **Loan book:** the measure adds the outstanding balance of every repayment record (₹37,567 cr). Taking only the latest record per account gives about ₹19,467 cr, which better represents a point-in-time loan book.
- **Active loans:** this counts every account with a repayment in the period, not only loans that are still open.
- **Source data consistency:** for most fact rows, the branch and product differ from those on the matching account. Cities also appear under several zones, and zone often differs from region. The data appears to be synthetic.
- **Targets:** achievement is very low for every branch, so the target scale or the definition of a deposit should be reviewed.
- **Model clean-up:** remove `DimAccount - Copy`, turn off Auto date/time, and rename `depositstarger(cr)` to `deposit_target(cr)`.

## How to run

1. Install Power BI Desktop.
2. Download the `.pbix` file and the seven CSV files.
3. Open `HDSC_BANK_PROJECT.pbix`.
4. To refresh, go to **Transform data > Data source settings** and change the paths from `C:\power bi\PR3\` to your own folder.
5. Use the side menu to move between pages (Ctrl + click in Power BI Desktop).

### Suggested repository structure

```text
├── README.md
├── HDSC_BANK_PROJECT.pbix
├── data/          (seven CSV files)
└── screenshots/   (three dashboard images)
```
## Author

- GitHub: [pranamiraj083-ship-it](https://github.com/pranamiraj083-ship-it)
- Project Repository: [HDFC-Bank-dashboard](https://github.com/pranamiraj083-ship-it/HDFC-Bank-dashboard)
- 
# project link 
- Large project file (Google Drive): [Download](https://drive.google.com/file/d/1pc8NhkboI20yOIOC7awlXCfYKKwjzLsD/view?usp=sharing)
