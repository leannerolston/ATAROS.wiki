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