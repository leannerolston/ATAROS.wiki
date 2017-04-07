# Data Preparation 

1.  Changed stance column to factor:
- fine_annotated_binary_features$stance <- as.factor(fine_annotated_binary_features$stance)

2. Collapsed stance 3 into stance 2:

     fine_annotated_binary_features$stance[fine_annotated_binary_features$stance == 3] <- 2

     fine_annotated_binary_features$stance <- factor(fine_annotated_binary_features$stance)

     table(fine_annotated_binary_features$stance)

| 0    |    1  |    2 | 
| --   | ----  | ---- |
| 3718 | 6311  | 3340 |

3.  Data Breakdowns:
-  Stance vs none:

     binary_stance_vs_none <- fine_annotated_binary_features
     binary_stance_vs_none$stance[binary_stance_vs_none$stance == 2] <- 1
     binary_stance_vs_none$stance <- factor(binary_stance_vs_none$stance)
     table(binary_stance_vs_none$stance)

|   0  | 1    |
| ---  | ---  | 
| 3718 | 9651 | 

-  Strong vs Weak

     binary_strong_vs_weak <- fine_annotated_binary_features[fine_annotated_binary_features$stance != 0,]
     binary_strong_vs_weak$stance <- factor(binary_strong_vs_weak$stance)
     table(binary_strong_vs_weak$stance)

| 1  | 2   |
|----|-----| 
|6311| 3340| 




