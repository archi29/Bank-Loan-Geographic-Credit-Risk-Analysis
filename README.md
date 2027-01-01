### **Geographic Credit Risk \& Portfolio Concentration Analysis**



#### Project Overview



This project analyzes geographic differences in loan charge-off rates and lending concentration using Tableau.



The objective is to identify states with comparatively higher observed credit risk and examine how credit risk relates to the volume of closed loans.



##### Business Questions



* Which states have the highest observed loan charge-off rates?



* Which states account for the greatest number of charged-off loans?



* How does charge-off rate relate to closed-loan volume across states?



* Which geographic markets may warrant further credit risk monitoring?



###### Tools Used



Tableau – interactive data visualization and dashboard development



Excel – source data preparation



Python – supporting statistical analysis



###### Dashboard Components



* State Geographic Risk Map



* State Risk Ranking



* State Risk vs Volume



* State Charged-Off Count Ranking



* State Risk by Loan Grade



* Methodology \& Limitations Dashboard



###### Key Metrics



**Charge-Off Rate**



Charged-off loans divided by closed loans.



Closed loans include Fully Paid and Charged Off loans. Current loans are excluded because their final repayment outcome is not yet known.



###### Data Preparation



* Included Fully Paid and Charged Off loans in the charge-off rate denominator.



* Excluded Current loans from final-outcome comparisons.



* Applied a minimum threshold of 100 closed loans per state for state-level comparisons.



###### Statistical Analysis



A Chi-square test of independence was used to examine the association between loan grade and final loan outcome.



* Chi-square statistic: 1,548.86
* Degrees of freedom: 6
* P-value: < 0.001
* Cramer's V: 0.203



The result indicates a statistically significant association. It does not establish causation.



###### Limitations



* The analysis is descriptive and does not establish causation.
* State-level results may be influenced by differences in borrower characteristics and loan composition.
* States with fewer than 100 closed loans are excluded from the main comparisons.
* Historical loan outcomes should not be interpreted as current market risk.



###### Repository Contents



**Tableau/** – packaged Tableau workbook and dashboard preview



**Documentation/** – methodology and data dictionary



###### Author



**Archita Mandol**

