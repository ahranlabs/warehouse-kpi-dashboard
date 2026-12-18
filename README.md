# Warehouse KPI dashboard (Excel)

A working Excel dashboard for a distribution centre. One row of figures per working day
goes in; weekly totals, four headline numbers and four charts come out. Built as a
portfolio sample with AI-assisted development, then tested. All figures are invented.

![The Dashboard sheet as Excel prints it](screenshots/1%20Dashboard%20in%20Excel.png)

## What it shows

| Number | How it is worked out | Compared with |
|---|---|---|
| Orders shipped | Total for the week | Previous week |
| On-time shipping | 1 − late orders ÷ orders shipped | Previous 4 weeks |
| Pick rate | Lines picked ÷ picking labour hours | First week shown |
| Pick accuracy | 1 − pick errors ÷ lines picked | Previous week |

Charts: orders shipped by week (chosen week highlighted), on-time shipping against its
target, pick rate against its target, and late orders by cause for the 30 days to the end
of the chosen week, largest first.

## Try it (2 minutes)

1. Open `Warehouse KPI dashboard.xlsx` in Excel.
2. On **Dashboard**, click the yellow `Oct 19, 2026` cell and pick another week from the
   list. Every number, the highlighted bar and the late-orders chart change.
3. Change a target, for example on-time shipping from 97.0% to 98.0%. "met" turns to
   "missed" and the dashed target line moves.
4. On **Daily data**, add a day under the last row (for example Mon Oct 26, 2026 with some
   numbers in the blue columns). The weekly table rolls forward to the latest 8 weeks and
   Oct 26 appears in the week list.
5. **Weekly figures** shows every number the dashboard uses, so each one can be checked.

## Sheets

| Sheet | What it is |
|---|---|
| Dashboard | Week picker, 4 headline numbers with targets, 4 charts |
| Weekly figures | The latest 8 weeks, the comparisons for the chosen week, the late-orders ranking |
| Daily data | 40 working days of sample data (Aug 31 to Oct 23, 2026), with room for 260 more |
| How to use | Colour key, definitions and the built-in checks |

## Checks and testing

- A date entered twice, or a day with more late orders than orders shipped, turns red.
- Count columns accept only whole numbers of 0 or more.
- Each number is checked against its target as it is shown, so "met", "missed" and the red
  cells always agree with what you see: 99.50% meets a 99.50% target.
- Tested: switching weeks, choosing the first week (no earlier data), adding a new day, and
  two causes with the same count. The workbook recalculates with 0 formula errors.

## How a client version would connect

- **Data in:** Power Query fills Daily data from the client's warehouse management system,
  ERP or carrier reports, so the dashboard updates with Data > Refresh All.
- **Sharing:** the same model moves to Power BI for the web and phones.
- **More KPIs on request:** dock-to-stock time, inventory accuracy, cost per order, labour
  by shift.

Works in Microsoft Excel 2010 or later (Windows or Mac) and Excel for the web. No macros.

## Files

| File | What it is |
|---|---|
| `Warehouse KPI dashboard.xlsx` | The workbook: Dashboard, Weekly figures, Daily data, How to use |
| `screenshots\` | 2 pictures for the portfolio: the Dashboard and Weekly figures, as Excel prints them |
| `video\` | A 68-second video with captions: the "Try it" steps, each done in Excel and shown as Excel prints the result |
