# Binary Model
Fine annotations removed.  Fixed Gamma (2^(-1)).  Tuned cost.  Support Vectors taken from original data set.

| Model                  | Gamma | Cost | Error      | CSV Model | Gamma | Cost | Error     | 
|----------------------- | ----- | ---- | ---------- | --------- | ----- | ---- | -----     |
| 2-way (stance vs.none) | 0.5   | 0.5  | 0.2204358  |           | 0.5   | 0.5  | 0.4344599 |    
| 2-way (weak vs. strong)| 0.5   | 2    | 0.2991394  |           | 0.5   | 0.5  | 0.4355783 | 

[[3-way_rankings]]

[[2-way_rankings]]

[[feature-addition]]

[[pairwise-comparison]] 

# Unigram Baseline 

| Model            | Gamma | Cost | Error    |
| -----            | ----- | ---- | -----    |
| stancee vs. none | 0.5   | 2    | 0.1746288|
| strong vs. weak  | 0.125 | 1    | 0.2434326| 