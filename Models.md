# Categorical 

| Model           | Gamma  | Cost | Avg Accuracy* | Raw SV rankings                 | Scaled SV rankings                 | 
|-----------------| -----  | ---- | --------      | -------                         | ----------                         |
| stance vs.none  | 0.04   | 1    | 0.7829985     | [rankings](cat_svn_rankings_raw)|[rankings](cat_svn_rankings_scaled) |   
| weak vs. strong | 0.04   | 1    | 0.7355104     | [rankings](cat_wvs_rankings_raw)|[rankings](cat_wvs_rankings_scaled) |

# Unigram 

| Model           | Gamma  | Cost | Avg Accuracy*| Raw SV Rankings                  | Scaled SV rankings                 |  
| ------          | -----  | ---- | ------------ |------------                      | ----------                         |
| stance vs. none | 0.0013 | 1    |              | [rankings](uni_svn_rankings_raw) |[rankings](uni_svn_rankings_scaled) | 
| weak vs. strong | 0.0013 | 1    | 0.7409858    | [rankings](cat_wvs_rankings_raw) |[rankings](cat_wvs_rankings_scaled) |


* 10-fold cross validation, 80/20 split on speakers. 