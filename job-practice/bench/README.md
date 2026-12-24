# What a CV word checker can miss

“I did not use Python or SQL” matched both Python and SQL. “Handled client grievances” matched none of the words in “Resolve customer complaints.” Read the whole line before you change your CV.

## Seven checks you can repeat

We ran seven fictional pairs through OffLadder’s English CV word comparison on 24 December 2026. We ran each pair separately and recorded the line it selected, the shared words and the words it flagged for review. We used no AI rewrite.

Open the [free CV checker](https://offladder.com/cv#match). Paste the two input columns from one row, keeping line breaks, and select **Compare my CV**. “None” means the checker returned an empty result for that field. [CHECKS.csv](CHECKS.csv) preserves the original line breaks and leaves empty output fields blank.

| Test | Job description | CV or resume | Closest line | Shared words | Check the wording |
| --- | --- | --- | --- | --- | --- |
| Closest line | Excel budget reports | Scheduled supplier calls.<br>Prepared budget reports in Excel. | Prepared budget reports in Excel. | Excel, budget, reports | None |
| Word endings | Train staff and manage budgets | Trained new staff and managed a budget. | Trained new staff and managed a budget. | Train, staff, manage, budgets | None |
| Related wording | Resolve customer complaints | Handled client grievances. | None | None | Resolve, customer, complaints |
| Tool names | SQL | Queried MySQL tables. | None | None | SQL |
| Negation | Python and SQL | I did not use Python or SQL. | I did not use Python or SQL. | Python, SQL | None |
| Separate lines | SQL and forecasting | Wrote SQL queries.<br>Handled forecasting for retail sales. | Wrote SQL queries. | SQL | None |
| One shared word | Python automation for inventory forecasting | Built a Python app. | None | None | automation, inventory, forecasting |

## Why a word can disappear from both lists

**Job description**

> SQL and forecasting

**CV or resume**

> Wrote SQL queries.  
> Handled forecasting for retail sales.

The checker returned “Wrote SQL queries.” Both lines matched one word, so it picked the first. The shared words list showed SQL. Forecasting appeared elsewhere in the CV, so the checker left it off the review list too.

Try swapping the two lines. If those tasks were separate, keep them separate. Only connect them if you actually used SQL for forecasting.
