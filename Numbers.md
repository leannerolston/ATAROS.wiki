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

| Model             | Top 10   | Middle 10 | Bottom 10 | 
| -----             | -----     | --------   | --------   | 
| Stance Vs None 3I | 0.6892346 | 0.7238968  | 0.7337237  | 
| Stance vs None 6B | 0.6813795 | 0.673873   | 0.6830057  | 
| Weak vs Strong 3I | 0.7162162 | 0.7164763  | 0.7340619  | 
| Weak vs Strong 6B | 0.5952426 | 0.6508655  | 0.5713453  | 

# Individual Accuracies

## Categorical Stance vs None, All data

Baseline:  11273/15501 = 0.7272434

| Feature         | Accuracy  | 
| -------         | -------   | 
| indefArt        | 0.7217956
| defArt          | 0.7179472
| questionmark    | 0.7288296
| comma           | 0.7294291
| exclamationmark | 0.7129687
| period          | 0.7196307
| ipron           | 0.5191168
| ppron           | 0.5836098
| firstPPron      | 0.7209776
| secondPPron     | 0.7259995
| thirdPPron      | 0.7205412
| singPPron       | 0.7248752
| plurPPron       | 0.7149929
| pronoun         | 0.6540119
| conj            | 0.7266031
| function_word   | 0.7173168
| prep            | 0.5359189
| nonflu          | 0.7151475
| filler          | 0.7233259
| swear           | 0.7200365
| tentat          | 0.7324589
| differ          | 0.728399
| discrep         | 0.7215042
| certain         | 0.726175
| auxverb         | 0.5743351


## Categorical Stance vs None, 3I

Baseline: 6015 / (2052 + 6015) = 0.7456303

| Feature         | Accuracy  | 
| -------         | -------   | 
| indefArt        | 0.7488648
| defArt          | 0.7536837
| questionmark    | 0.7448365
| comma           | 0.7448916
| exclamationmark | 0.744734
| period          | 0.7418043
| ipron           | 0.588826
| ppron           | 0.5226155
| firstPPron      | 0.744626
| secondPPron     | 0.7424081
| thirdPPron      | 0.7417776
| singPPron       | 0.7535871
| plurPPron       | 0.7500286
| pronoun         | 0.6564549
| conj            | 0.7359927
| function_word   | 0.7287416
| prep            | 0.5295633
| nonflu          | 0.7508484
| filler          | 0.7444995
| swear           | 0.7543535
| tentat          | 0.7465937
| differ          | 0.7457774
| discrep         | 0.7474239
| certain         | 0.7506581
| auxverb         | 0.5395376


##  Categorical Stance vs None, 6B

Baseline: 5278 / (2176 + 5258) = 0.7099812 

| Feature         | Accuracy  | 
| -------         | -------   | 
| indefArt        | 0.6898374
| defArt          | 0.7023499
| questionmark    | 0.7274958
| comma           | 0.588638
| exclamationmark | 0.718746
| period          | 0.6477273
| ipron           | 0.5251142
| ppron           | 0.625877
| firstPPron      | 0.5090748
| secondPPron     | 0.7191905
| thirdPPron      | 0.6903119
| singPPron       | 0.4952871
| plurPPron       | 0.6433154
| pronoun         | 0.6788607
| conj            | 0.5533496
| function_word   | 0.7216271
| prep            | 0.5169307
| nonflu          | 0.7065174
| filler          | 0.7067128
| swear           | 0.7179552
| tentat          | 0.4473616
| differ          | 0.6323314
| discrep         | 0.5272968
| certain         | 0.6916624
| auxverb         | 0.6239521


## Categorical Weak vs Strong, All

Baseline: 7226 / (7926 + 3347) = 0.6410006 

| Feature         | Accuracy  | 
| -------         | -------   | 
| indefArt        | 0.7072282
| defArt          | 0.6863595
| questionmark    | 0.7054196
| comma           | 0.5881982
| exclamationmark | 0.7012863
| period          | 0.6972534
| ipron           | 0.6592987
| ppron           | 0.6145455
| firstPPron      | 0.6454404
| secondPPron     | 0.7027428
| thirdPPron      | 0.7026827
| singPPron       | 0.6705683
| plurPPron       | 0.6820402
| pronoun         | 0.5519448
| conj            | 0.668752
| function_word   | 0.4835779
| prep            | 0.6314043
| nonflu          | 0.6189892
| filler          | 0.7108608
| swear           | 0.7099101
| tentat          | 0.6552207
| differ          | 0.7105305
| discrep         | 0.6978476
| certain         | 0.6795088
| auxverb         | 0.6416473



## Categorical Weak vs Strong, 3I

Baseline: 4676 / (4676 + 1339) = 0.7773899 

| Feature         | Accuracy  | 
| -------         | -------   | 
| indefArt        | 0.7672565
| defArt          | 0.7203688
| questionmark    | 0.7946488
| comma           | 0.7698759
| exclamationmark | 0.7888852
| period          | 0.7592803
| ipron           | 0.6786048
| ppron           | 0.7056709
| firstPPron      | 0.7001623
| secondPPron     | 0.7842656
| thirdPPron      | 0.7424893
| singPPron       | 0.7111514
| plurPPron       | 0.7326651
| pronoun         | 0.7224622
| conj            | 0.704104
| function_word   | 0.7954694
| prep            | 0.7804395
| nonflu          | 0.7806028
| filler          | 0.7854666
| swear           | 0.775935
| tentat          | 0.7989648
| differ          | 0.7422987
| discrep         | 0.7378366
| certain         | 0.756249
| auxverb         | 0.6519472


## Categorical Weak vs Strong, 6B

Baseline: 3250 / (3250 + 2008) = 0.6181057


| Feature         | Accuracy  | 
| -------         | -------   | 
| indefArt        | 0.3972842
| defArt          | 0.4504786
| questionmark    | 0.3862146
| comma           | 0.6116063
| exclamationmark | 0.3672294
| period          | 0.3793935
| ipron           | 0.6321282
| ppron           | 0.5889034
| firstPPron      | 0.5447038
| secondPPron     | 0.4389729
| thirdPPron      | 0.381986
| singPPron       | 0.6080067
| plurPPron       | 0.3741888
| pronoun         | 0.5868459
| conj            | 0.6304265
| function_word   | 0.5965583
| prep            | 0.6507405
| nonflu          | 0.6096856
| filler          | 0.4453675
| swear           | 0.3946028
| tentat          | 0.4757212
| differ          | 0.6426285
| discrep         | 0.5184037
| certain         | 0.3906514
| auxverb         | 0.6287381

