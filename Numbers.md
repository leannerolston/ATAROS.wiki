# Categorical

Train on one task, test on the other:

| Experiment      | Train   | Test | Accuracy  |
| -------         | ------  | ---- | -----     |
| Stance vs None  | 3I      | 6B   | 0.7032553 |
| Stance vs None  | 6B      | 3I   | 0.6935664 |
| Weak vs Strong  | 3I      | 6B   | 0.6787752 | 
| Weak vs Strong  | 6B      | 3I   | 0.6029925 | 

# Unigram 

| Experiment      | Train   | Test | Accuracy  |
| -------         | ------  | ---- | -----     |
| Stance vs None  | 3I      | 6B   | 0.701103 |
| Stance vs None  | 6B      | 3I   | 0.6443535 |
| Weak vs Strong  | 3I      | 6B   | 0.6572841 | 
| Weak vs Strong  | 6B      | 3I   | 0.6751455 | 

Greedy algorithm that finds the feature yielding the top accuracy, then the top 2, then top 3, and so on until the features are depleted.

[[Top-Paths]] 
