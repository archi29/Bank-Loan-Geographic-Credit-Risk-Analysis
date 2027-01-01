### Methodology



##### 1\. Project Overview



This project examines historical loan performance across U.S. states to identify geographic differences in credit risk.



The objective is to identify states with higher observed loan charge-off rates and determine which geographic markets may warrant additional credit risk monitoring.



##### 2\. Business Questions



The analysis addresses the following questions:



* Which U.S. states have the highest observed charge-off rates?
* Which states account for the largest number of charged-off loans?
* How does charge-off rate compare with closed-loan volume across states?
* Does geographic credit risk vary across loan grades?
* Which states may warrant additional monitoring based on historical loan performance?



##### 3\. Data Source



The analysis uses a historical loan-level dataset containing borrower information, loan characteristics, loan performance and geographic information.



\- Total records: 38,576

\- Geographic coverage: 50 U.S. states

\- Main geographic field: *address\_state*

\- Loan outcome field: *loan\_status*



##### 4\. Data Preparation



Loan records were categorized based on their final loan status.



**Included loan statuses:**

* Fully Paid
* Charged Off



**Excluded loan status:**

* Current



Current loans were excluded because their final repayment outcomes were not yet known.



After filtering, the analysis included 37,478 closed loans.



##### 5\. Key Definitions



**Closed Loans**: Loans with a final status of Fully Paid or Charged Off.



**Charged-Off Loans**: Loans classified as Charged Off.



**Charge-Off Rate**: The percentage of closed loans that were charged off.



**Formula**:



**Charge-Off Rate** = (Charged-Off Loans / Total Closed Loans) × 100



##### 6\. Tableau Calculated Fields



The following calculated fields were created:



* Closed Loan Flag : Identifies loans that are Fully Paid or Charged Off.
* Charged Off Loan Flag: Identifies loans with a Charged Off status.
* State Closed Loan Count: Calculates the number of closed loans by state.
* State Charged Off Loan Count: Calculates the number of charged-off loans by state.
* State Charge-Off Rate: Calculates the percentage of closed loans charged off in each state.
* Closed Loan Amount: Calculates the loan amount for closed loans.
* KPI - Total Closed Loans: Calculates the total number of closed loans.
* KPI - Total Charged-Off Loans: Calculates the total number of charged-off loans.
* KPI - Portfolio Charge-Off Rate: Calculates the overall portfolio charge-off rate.



##### 7\. Geographic Analysis



The Tableau dashboard includes the following visualizations:



**A. State Geographic Risk Map**

Displays the observed charge-off rate across U.S. states. Colour intensity represents charge-off rate, while circle size represents closed-loan volume.



**B. State Risk Ranking**

Ranks states based on their observed charge-off rates to identify geographic areas with relatively higher historical charge-off rates.



**C. State Risk vs. Volume**

Compares the number of closed loans against the observed charge-off rate to examine the relationship between loan volume and historical credit risk.



**D. State Charged-Off Count Ranking**

Ranks states by the total number of charged-off loans to identify where the largest number of historical charge-offs occurred.



**E. State Risk by Loan Grade**

Compares charge-off rates across states and loan grades to examine differences in historical loan performance across credit grades.



##### 8\. Minimum Sample Size



A minimum threshold of 100 closed loans per state was applied to the primary geographic comparisons.



This project-specific threshold helps reduce the influence of very small state-level samples, where a small number of loans could produce unusually high or low charge-off rates.



States below this threshold were excluded from the primary comparisons.



##### 9\. Statistical Analysis



A Chi-Square Test of Independence was conducted separately to examine the association between loan grade and final loan outcome.



Results:



\- Chi-Square Statistic: 1,548.86

\- Degrees of Freedom: 6

\- P-value: Less than 0.001

\- Cramer's V: 0.203



The results indicate a statistically significant association between loan grade and final loan outcome. However, this does not establish causation.



##### 10\. Limitations



* The analysis uses historical loan performance and does not predict future credit losses.
* Current loans were excluded because their final repayment outcomes were unknown.
* Differences in borrower characteristics and loan composition across states may influence observed charge-off rates.
* The 100-closed-loan threshold reduces the influence of very small samples but does not eliminate sampling uncertainty.
* Observed geographic differences do not necessarily mean that location itself causes higher credit risk.
* The results should not be interpreted as current market-risk estimates.



##### 11\. Conclusion



The analysis provides a geographic view of historical loan performance and identifies differences in observed charge-off rates and charged-off loan volumes across U.S. states.



These findings can support further investigation and help inform where additional credit risk monitoring may be useful.

