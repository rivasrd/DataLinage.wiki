This is the first project I am sharing with the community.

# Challenge: 
We have encountered company global security restrictions that limit our ability to implement solutions using Purview as it's forbidden to scan Power BI Tenancy. One of the key challenges is establishing reliable data lineage from Databricks to Power BI. This issue became particularly relevant during our year‑long migration of the data platform from SQL to Databricks.
_I won't expand on cybersecurity team excuses as we all know they prefer the company uses smoke signals instead of internet._

## * Use case 1:
When migrating a Table or a view to Databricks, I want to know how many datasets in databricks are affected and point them to the right source.

## * Use case 2
When any possible change in one of the sources could affect multiple datasets, we want to know where the change will propagate and depending on the risk, create to test the reports.


