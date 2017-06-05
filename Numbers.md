# Testing on FCIC

| Experiment      | Train Set | Accuracy  | Max-class Baseline | -Duplicates | 
| -----------     | -------   | -------   | -------            | ---------   | 
| Categorical SVN | 3I        | 0.779316  | 0.7239414 (1)      | 0.7825733   | 
| Categorical SVN | 6B        | 0.7589577 |                    | 0.7638436   | 
| Categorical SVN | Combined  | 0.7801303 |                    | 0.7882736   | 
| Unigram SVN     | 3I        | 0.7223127 |                    | 0.7565147   | 
| Unigram SVN     | 6B        | 0.7459283 |                    | 0.730456    | 
| Unigram SVN     | Combined  | 0.7605863 |                    | 0.713355    | 
| Categorical WVS | 3I        | 0.4938133 | 0.6681665 (2)      | 0.4983127   | 
| Categorical WVS | 6B        | 0.6569179 |                    | 0.6535433   | 
| Categorical WVS | Combined  | 0.6141732 |                    | 0.6085489   | 
| Unigram WVS     | 3I        | 0.5016873 |                    | 0.5073116   | 
| Unigram WVS     | 6B        | 0.6614173 |                    | 0.6501687   | 
| Unigram WVS     | Combined  | 0.6175478 |                    | 0.6197975   | 

## FCIC Baselines:

Baselines:
 
      > table(fcic_categorical_stance_vs_none$stance)
         0   1
       339 889
       > 889 / (889 + 339)
       [1] 0.7239414

       > table(fcic_categorical_weak_vs_strong$stance)
         1   2
       295 594
       > 594 / (295 + 594)
       [1] 0.6681665


# Training / Test on ATAROS  

Train on one task, test on the other.  Single training/test cycle.  

## Categorical

| Experiment      | Train   | Test | Accuracy  | 1-Baseline| -Duplicates | 1-Baseline |  
| -------         | ------  | ---- | -----     | -----     |  ------     | ------     | 
| Stance vs None  | 3I      | 6B   | 0.712806  | 0.7099812 | 0.7863765   | 0.779754   | 
| Stance vs None  | 6B      | 3I   | 0.6865006 | 0.7456303 | 0.7603404   | 0.8097021  | 
| Weak vs Strong  | 3I      | 6B   | 0.6835299 | 0.6181057 | 0.6229071   | 0.535307   | 
| Weak vs Strong  | 6B      | 3I   | 0.5996675 | 0.7773899 | 0.5158713   | 0.7351272  | 

## Unigram 

| Experiment      | Train   | Test | Accuracy  | 1-Baseline| -Duplicates | 1-Baseline  | 
| -------         | ------  | ---- | -----     | ------    | ---------   | ------      | 
| Stance vs None  | 3I      | 6B   | 0.701103  | 0.7099812 | 0.779754    | 0.779754    | 
| Stance vs None  | 6B      | 3I   | 0.6443535 | 0.7456303 | 0.8097021   | 0.8097021   | 
| Weak vs Strong  | 3I      | 6B   | 0.6572841 | 0.6181057 | 0.5857802   | 0.535307    | 
| Weak vs Strong  | 6B      | 3I   | 0.6751455 | 0.7773899 | 0.2648728   | 0.7351272   | 

# Sample majority class down to match size of minority class.

Use 5-fold cross validation to select subset of majority class. Remove weights.

## Categorical

| Experiment      | Train   | Test | Accuracy  | Data size | 
| -------         | ------  | ---- | -----     | ------    | 
| Stance vs None  | 3I      | 6B   | 0.6891041 | 2052 * 2  | 
| Stance vs None  | 6B      | 3I   | 0.661138  | 2176 * 2  | 
| Weak vs Strong  | 3I      | 6B   | 0.657132  | 1339 * 2  | 
| Weak vs Strong  | 6B      | 3I   | 0.6673982 | 2008 * 2  | 

## Unigram

| Experiment      | Train   | Test | Accuracy  | Data size | 
| -------         | ------  | ---- | -----     | ------    | 
| Stance vs None  | 3I      | 6B   | 0.563223  | 2052 * 2  | 
| Stance vs None  | 6B      | 3I   | 0.4843188 | 2176 * 2  | 
| Weak vs Strong  | 3I      | 6B   | 0.6674781 | 1339 * 2  | 
| Weak vs Strong  | 6B      | 3I   | 0.7298088 | 2008 * 2  | 