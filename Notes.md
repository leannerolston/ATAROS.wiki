Correlations: 

Auxverb + pronouns: highly correlated for all: 0.75 - 0.85 for all categorical.  Remnant of task?
Nonflu + Comma: 0.60 - 0.65. 

How to map these correlations to task?

As indiv feature Auxverb and pronoun both got less than baseline. 
Comma got better than baseline for SVN.  Nonflu got well above for everything with SVN6B. 



# RowSum:

Added a rowsum column to categorical data. Got a 1% improvement across the board on all data (wasn't expecting bump for SVN, only WVS):

       [1] "Categorical Stance vs None - Train on 3I"
       [1] 0.712537
       [1] "Categorical Stance vs None - Train on 6B"
       [1] 0.6871204
       [1] "Categorical Strong vs Weak - Train on 3I"
       [1] 0.6841004
       [1] "Categorical Strong vs Weak - Train on 6B"
       [1] 0.6004988

Less than 1% bump for Duplicates Removed:

       [1] "Categorical Stance vs None - Train on 3I"
       [1] 0.7871334
       [1] "Categorical Stance vs None - Train on 6B"
       [1] 0.7605106
       [1] "Categorical Strong vs Weak - Train on 3I"
       [1] 0.624363
       [1] "Categorical Strong vs Weak - Train on 6B"
       [1] 0.5162918

Try on FCIC?  

Distro of row sums is similar.

       > table(rowSums(fcic_categorical[, -(1:3)]))

         0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19 
         4  83  65  27  44  40  57  76  94 101  97 105 110 105  80  51  50  24  12   3
       > table(rowSums(categorical_features_binary[, -(1:3)]))

          0    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
         74 3294 1667  772  704  549  680  751  822  913  961  911  799  733  561  466
         16   17   18   19   20   21   22
        353  241  141   69   22   16    2

