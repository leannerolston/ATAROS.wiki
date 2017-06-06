# ATAROS Data 

## Categorical 

| Experiment     | Train | Test | Raw Accuracy | + Row Sum | 1-Baseline | 
| ------------   | ----- | ---- | -----        | --------  | ----       |
| All Data       |       |      |              |           |
| Stance vs None | 3I    | 6B   | 0.712806     | 0.712537  | 0.7072908  | 
| Stance vs None | 6B    | 3I   | 0.6865006    | 0.6871204 | 0.7456303  | 
| Weak vs Strong | 3I    | 6B   | 0.6835299    | 0.6841004 | 0.6425465  | 
| Weak vs Strong | 6B    | 3I   | 0.5996675    | 0.6004988 | 0.7773899  | 
| -Duplicates    |       |      |              |           |            |
| Stance vs None | 3I    | 6B   | 0.7863765    | 0.7871334 | 0.779754   | 
| Stance vs None | 6B    | 3I   | 0.7603404    | 0.7605106 | 0.8097021  | 
| Weak vs Strong | 3I    | 6B   | 0.6229071    | 0.624363  | 0.535307   | 
| Weak vs Strong | 6B    | 3I   | 0.5158713    | 0.5162918 | 0.7351272  | 


## Unigram 

| Experiment     | Train | Test | Raw Accuracy | 1-Baseline | 
| ------------   | ----- | ---- | -----        | -------    |
| All Data       |       |      |              |            |
| Stance vs None | 3I    | 6B   | 0.701103     | 0.7072908  | 
| Stance vs None | 6B    | 3I   | 0.6443535    | 0.7456303  | 
| Weak vs Strong | 3I    | 6B   | 0.6572841    | 0.6425465  | 
| Weak vs Strong | 6B    | 3I   | 0.6751455    | 0.7773899  | 
| -Duplicates    |       |      |              |            | 
| Stance vs None | 3I    | 6B   | 0.779754     | 0.779754   | 
| Stance vs None | 6B    | 3I   | 0.8097021    | 0.8097021  | 
| Weak vs Strong | 3I    | 6B   | 0.5857802    | 0.535307   | 
| Weak vs Strong | 6B    | 3I   | 0.2648728    | 0.7351272  | 


# FCIC 

## Categorical 

| Experiment     | Train | Raw Accuracy | + Row Sum   | 1-Baseline | 
| --------       | ----  | -----------  | -------     | --------   | 
| All Data       |       |              |             |            |
| Stance vs None | 3I    | 0.779316     | 0.7801303   | 0.7245314  | 
| Stance vs None | 6B    | 0.7589577    | 0.7687296   | 
| Stance vs None | Comb  | 0.7801303    | 0.7915309   |
| Weak vs Strong | 3I    | 0.4938133    | 0.5106862   | 0.6681665* | 
| Weak vs Strong | 6B    | 0.6569179    | 0.6614173   |            | 
| Weak vs Strong | Comb  | 0.6141732    | 0.6209224   |            | 
| -Duplicates    |       |              |             |            | 
| Stance vs None | 3I    | 0.7825733    | 0.7850163   | 0.7245314  | 
| Stance vs None | 6B    | 0.7638436    | 0.7850163   |            |
| Stance vs None | Comb  | 0.7882736    | 0.7947883   |            | 
| Weak vs Strong | 3I    | 0.4983127    | 0.5253093   | 0.6681665* | 
| Weak vs Strong | 6B    | 0.6535433    | 0.6659168   | 
| Weak vs Strong | Comb  | 0.6085489    | 0.6344207   | 

* Max class is 2 

## Unigram 

| Experiment     | Train | Raw Accuracy | 1-Baseline  | 
| -----------    | ----- | ---------    | ----        | 
| All Data       |       |              |             | 
| Stance vs None | 3I    | 0.7223127    | 0.7245314   | 
| Stance vs None | 6B    | 0.7459283    |             | 
| Stance vs None | Comb  | 0.7605863    | 
| Weak vs Strong | 3I    | 0.5016873    | 0.6681665*  | 
| Weak vs Strong | 6B    | 0.6614173    |             |
| Weak vs Strong | Comb  | 0.6175478    |             | 
| -Duplicates    |       |              |             | 
| Stance vs None | 3I    | 0.7565147    | 0.7245314   | 
| Stance vs None | 6B    | 0.730456     | 
| Stance vs None | Comb  | 0.713355     | 
| Weak vs Strong | 3I    | 0.5073116    | 0.6681665*  | 
| Weak vs Strong | 6B    | 0.6501687    | 
| Weak vs Strong | Comb  | 0.6197975    | 

TODO: Verify that the Unigram is working!  Is it using the intersection?  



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