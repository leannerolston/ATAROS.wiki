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


