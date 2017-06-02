# Entire Feature Set 

Train on one task, test on the other.  Single training/test cycle.  

## Categorical

| Experiment      | Train   | Test | Accuracy  | 1-Baseline|  
| -------         | ------  | ---- | -----     | -----     |  
| Stance vs None  | 3I      | 6B   | 0.712806  | 0.7099812 | 6B
| Stance vs None  | 6B      | 3I   | 0.6865006 | 0.7456303 | 3I
| Weak vs Strong  | 3I      | 6B   | 0.6835299 | 0.6181057 | 6B
| Weak vs Strong  | 6B      | 3I   | 0.5996675 | 0.7773899 | 3I

## Unigram 

| Experiment      | Train   | Test | Accuracy  | 1-Baseline|
| -------         | ------  | ---- | -----     | ------    | 
| Stance vs None  | 3I      | 6B   | 0.701103  | 0.7099812 |
| Stance vs None  | 6B      | 3I   | 0.6443535 | 0.7456303 |
| Weak vs Strong  | 3I      | 6B   | 0.6572841 | 0.6181057 | 
| Weak vs Strong  | 6B      | 3I   | 0.6751455 | 0.7773899 | 

# Sample majority class down to match size of minority class.

Use 5-fold cross validation to select subset of majority class. Remove weights.

## Categorical

| Experiment      | Train   | Test | Accuracy  | 1-Baseline|
| -------         | ------  | ---- | -----     | ------    | 
| Stance vs None  | 3I      | 6B   | 0.7537888 | 0.7099812 | 
| Stance vs None  | 