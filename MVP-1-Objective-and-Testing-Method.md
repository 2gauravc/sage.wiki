## Objective (Hypothesis)
### 1 Hypothesis: Trained Model does better than original DaVinci Model

| # | Metric                                                                                                                                                              | Baseline | Remarks                                    |
|---|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------------------------------------------|
| 1 | Overall query success rate                                                                                                                                          | 45%      | Query success rate should improve          |
| 2 | Instances of common error (42703, 42883) should reduce                                                                                                              |          | Identified in the training data as O2 == 1 |
| 3 | Model should be able to apply training queries to new 'values': e.g. if trainign is done for 'APAC' sales report, it should be able to generate  EMEA sales report  | NA       | Identified in the training data as O3 == 1 |


### 2 Hypothesis: Performance is comparable to default models of PowerBI (Q&A) / Tableau (Ask Data)


## Testing Method: 

A. List 150 questions and ask on Sage:  
- Likely success: ~70   
- Likely failures: ~80   

B. Provide right SQLs for the failures via Sage Front End (~80)   

C. Split the failures into Train / Test (70:30)   
- Train samples 56 (70% of 80)   

D. Train the mode   

E. Run the model on Test (~24) + Earlier successes (~70)   



