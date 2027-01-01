##### Data Dictionary



###### 1\. Overview



This document describes the key dataset fields and calculated fields used in the Geographic Credit Risk Analysis project.



The dataset contains historical loan-level information, including borrower characteristics, loan details, repayment outcomes and geographic information.



###### 2\. Original Dataset Fields



&#x20;  **Field                           Description                                         Usage in Analysis**

**\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_**



&#x20;   id                Unique identifier assigned to each loan               Identifies individual loan records

*loan\_status*            Current or final status of the loan           Identifies Fully Paid, Charged Off and Current loans

*address\_state*         U.S. state associated with the borrower                         Geographic analysis

*grade*                Loan credit grade assigned to the borrower                Compares charge-off rates by loan grade

*loan\_amount*                Original amount of the loan                    Examines loan amounts and closed-loan volume

*int\_rate*               Interest rate assigned to the loan               Describes loan pricing and risk characteristics

*term*                         Loan repayment term                                   Supports analysis by loan term

*annual\_income*         Borrower's reported annual income                          Borrower financial information

*dti*                         Debt-to-income ratio                           Measures borrower debt relative to income

*installment*              Scheduled monthly loan payment                          Describes repayment obligations

*total\_acc*             Total number of credit accounts reported                  Describes borrower credit history

*issue\_date*                   Date the loan was issued                             Identifies loan origination timing



###### 3\. Tableau Calculated Fields



&#x20;   **Calculated Field                                        Description                                                   Calculation**



**\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_**



*Closed Loan Flag*                           Identifies loans with a final repayment outcome             1 for Fully Paid or Charged Off; otherwise 0

*Charged Off Loan Flag*                               Identifies charged-off loans                            1 for Charged Off; otherwise 0

*State Closed Loan Count*                         Total closed loans within each state                            SUM of Closed Loan Flag

*State Charged Off Loan Count*                  Total charged-off loans within each state                       SUM of Charged Off Loan Flag

*State Charge-Off Rate*                 Percentage of closed loans charged off within each state              Charged-Off Loans / Closed Loans

*Closed Loan Amount*                      Loan amount for loans with a final repayment outcome    Loan amount for Fully Paid or Charged Off loans; otherwise 0

*KPI - Total Closed Loans*                Total number of closed loans in the filtered dataset                    SUM of Closed Loan Flag

*KPI - Total Charged-Off Loans*        Total number of charged-off loans in the filtered dataset                       SUM of Charged Off Loan Flag

*KPI - Portfolio Charge-Off Rate*           Overall charge-off rate for the filtered portfolio             Total Charged-Off Loans / Total Closed Loans



###### 4\. Important Business Definitions



**Fully Paid**: A loan that has been repaid in full.



**Charged Off**: A loan classified as a loss by the lender.



**Current**: A loan that has not yet reached a final repayment outcome.



**Closed Loan**: A loan with a final status of Fully Paid or Charged Off.



**Charge-Off Rate**: The proportion of closed loans that were charged off.



**Geographic Risk**: Differences in observed historical loan performance across geographic locations.



###### 5\. Data Filtering



The analysis includes:



* Fully Paid loans
* Charged Off loans



The analysis excludes:



* Current loans



A minimum of 100 closed loans per state is applied to the primary geographic comparisons.

