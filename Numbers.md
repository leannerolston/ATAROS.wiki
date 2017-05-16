# Entire Feature Set 

Train on one task, test on the other.  Single training/test cycle.  


## Categorical

| Experiment      | Train   | Test | Accuracy  |
| -------         | ------  | ---- | -----     |
| Stance vs None  | 3I      | 6B   | 0.7032553 |
| Stance vs None  | 6B      | 3I   | 0.6935664 |
| Weak vs Strong  | 3I      | 6B   | 0.6787752 | 
| Weak vs Strong  | 6B      | 3I   | 0.6029925 | 

## Unigram 

| Experiment      | Train   | Test | Accuracy  |
| -------         | ------  | ---- | -----     |
| Stance vs None  | 3I      | 6B   | 0.701103  |
| Stance vs None  | 6B      | 3I   | 0.6443535 |
| Weak vs Strong  | 3I      | 6B   | 0.6572841 | 
| Weak vs Strong  | 6B      | 3I   | 0.6751455 | 


# Top Path 

Greedy algorithm that finds the feature yielding the top accuracy, then the top 2, then top 3, and so on until the features are depleted.  Used 5-fold cross validation.  

[[Top-Paths]] 

Max accuracy found with the first couple of features.

Done only to categorical features. 

# Feature Addition 

Using feature ranking from CSVMs, features are added starting at top ranked, then top 2, etc. Used 5-fold cross validation every round.  

## Categorical 

[[Feature-Addition-Categorical]] 

## Unigram 

Tracked only top 100 features.  

[[Feature-Addition-Unigram]]



### Validation of Ranking:
# Unigram 

| Model             | Top 100   | Middle 100 | Bottom 100 | 
| -----             | -----     | --------   | --------   | 
| Stance Vs None 3I | 0.8170504 | 0.7452375  | 0.7384075  | 
| Stance vs None 6B | 0.7659246 | 0.5198379  | 0.693223   | 
| Weak vs Strong 3I | 0.7435435 | 0.7261011  | 0.8034443  | 
| Weak vs Strong 6B | 0.6120446 | 0.4689221  | 0.3623639  | 

# Categorical 

| Model             | Top 100   | Middle 100 | Bottom 100 | 
| -----             | -----     | --------   | --------   | 
| Stance Vs None 3I | 0.6892346 | 0.7238968  | 0.7337237  | 
| Stance vs None 6B | 0.6813795 | 0.673873   | 0.6830057  | 
| Weak vs Strong 3I | 0.7162162 | 0.7164763  | 0.7340619  | 
| Weak vs Strong 6B | 0.5952426 | 0.6508655  | 0.5713453  | 


