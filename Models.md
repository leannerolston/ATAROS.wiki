# Categorical 

| Model           | Gamma  | Cost | Avg Accuracy* | Raw SV rankings                 | Scaled SV rankings                 | 
|-----------------| -----  | ---- | --------      | -------                         | ----------                         |
| stance vs.none  | 0.04   | 1    | 0.2739651     | [rankings](cat_svn_rankings_raw)|[rankings](cat_svn_rankings_scaled) |   
| weak vs. strong | 0.04   | 1    | 0.7299124     | [rankings](cat_wvs_rankings_raw)|[rankings](cat_wvs_rankings_scaled) |

      Error or accuracy?  ERROR. 
      > cat_weakstrong_tune$best.performance
      [1] 0.2634609
      > cat_stancenone_tune$best.performance
      [1] 0.2176646



# Unigram 

| Model           | Gamma  | Cost | Avg Accuracy*| Raw SV Rankings                  | Scaled SV rankings                 |  
| ------          | -----  | ---- | ------------ |------------                      | ----------                         |
| stance vs. none | 0.0013 | 1    | 0.2695784    | [rankings](uni_svn_rankings_raw) |[rankings](uni_svn_rankings_scaled) | 
| weak vs. strong | 0.0013 | 1    | 0.7325073    | [rankings](uni_wvs_rankings_raw) |[rankings](uni_wvs_rankings_scaled) |

      > uni_weakstrong_tune$best.performance
      [1] 0.2585847
      > uni_stancenone_tune$best.performance
      [1] 0.1643592



* 10-fold cross validation, 80/20 split on speakers. 




      > cat_stancenone_tune$best.performance
      [1] 0.2176646
      > uni_stancenone_tune$best.performance
      [1] 0.1643592

      > uni_stancenone_tune$performances
      dummyparameter     error  dispersion
      1              0 0.1643592 0.008200786

      > cat_stancenone_tune$performances
        dummyparameter     error dispersion
      1              0 0.2176646 0.01273814

