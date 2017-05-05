# Feature Addition

Using the ordering derived from Combinatorial Support Vectors to Add/remove features.

## Stance vs None, Ordered by Support Vectors pulled out of original data 

### Most to Least Important 

| Feature             | Accuracy       |
| ---------------     | ---------------| 
| "singPPron"         | 0.7072908      | 
| + "swear"           | 0.7072908      | 
| + "discrep"         | 0.7072908      | 
| + "nonflu"          | 0.6958569      | 
| + "thirdPPron"      | 0.7051386      | 
| + "comma"           | 0.7259887      | 
| + "questionmark"    | 0.6171644      | 
| + "plurPPron"       | 0.629809       | 
| + "period"          | 0.6424536      | 
| + "function_word"   | 0.7121334      | *
| + "ipron"           | 0.6879204      | 
| + "conj"            | 0.6802529      | 
| + "firstPPron"      | 0.6809255      | 
| + "prep"            | 0.6961259      | 
| + "ppron"           | 0.6996234      | 
| + "tentat"          | 0.6996234      | 
| + "defArt"          | 0.7027172      | *
| + "exclamationmark" | 0.7027172      | 
| + "differ"          | 0.7043315      | 
| + "filler"          | 0.7043315      | 
| + "indefArt"        | 0.7037934      | 
| + "secondPPron"     | 0.7033898      | 
| + "auxverb"         | 0.6985472      | 
| + "pronoun"         | 0.6982782      | 
| + "certain"         | 0.7033898      | 


### Least to Most Important

| Feature             | Accuracy       |
| ----------------    | ------------   |
| "certain"           | 0.7033898      | 
| + "pronoun"         | 0.6982782      | 
| + "auxverb"         | 0.6985472      | 
| + "secondPPron"     | 0.7033898      | 
| + "indefArt"        | 0.7037934      | 
| + "filler"          | 0.7043315      | 
| + "differ"          | 0.7043315      | 
| + "exclamationmark" | 0.7027172      | 
| + "defArt"          | 0.7027172      | 
| + "tentat"          | 0.7029863      | 
| + "ppron"           | 0.7002959      | 
| + "prep"            | 0.6970675      | 
| + "firstPPron"      | 0.6923594      | 
| + "conj"            | 0.689131       | 
| + "ipron"           | 0.6912833      | 
| + "function_word"   | 0.7110573      | 
| + "period"          | 0.6421846      | 
| + "plurPPron"       | 0.6299435      | 
| + "questionmark"    | 0.6171644      | 
| + "comma"           | 0.7259887      | 
| + "thirdPPron"      | 0.7051386      | 
| + "nonflu"          | 0.6958569      | 
| + "discrep"         | 0.7072908      | 
| + "swear"           | 0.7072908      | 
| + "singPPron"       | 0.7072908      | 


## Stance vs None, Ordered by Support Vectors calculated from the data (Scaled) 

### Most to Least Important 

| Feature             | Accuracy       |
| ----------------    | ------------   |
| "function_word"     | 0.7102502      | 
| + "period"          | 0.7102502      | 
| + "thirdPPron"      | 0.7102502      | 
| + "pronoun"         | 0.6821361      | 
| + "filler"          | 0.6822706      | 
| + "auxverb"         | 0.6967985      | 
| + "nonflu"          | 0.700834       | 
| + "prep"            | 0.6939736      | 
| + "singPPron"       | 0.6986817      | 
| + "secondPPron"     | 0.6985472      | 
| + "plurPPron"       | 0.6982782      | 
| + "ipron"           | 0.6877858      | 
| + "differ"          | 0.6818671      | 
| + "ppron"           | 0.6828087      | 
| + "indefArt"        | 0.68106        | 
| + "conj"            | 0.6892655      | 
| + "certain"         | 0.7051386      | 
| + "discrep"         | 0.696664       | 
| + "tentat"          | 0.6957224      | 
| + "comma"           | 0.6955878      | 
| + "defArt"          | 0.6976056      | 
| + "firstPPron"      | 0.6986817      | 
| + "questionmark"    | 0.7046005      | 
| + "exclamationmark" | 0.7028518      | 
| + "swear"           | 0.7033898



### Least to Most Important"

| Feature             | Accuracy       |
| ----------------    | ------------   |
| + "swear"           | 0.7033898      | 
| + "exclamationmark" | 0.7028518      | 
| + "questionmark"    | 0.7046005      | 
| + "firstPPron"      | 0.6986817      | 
| + "defArt"          | 0.6976056      | 
| + "comma"           | 0.6955878      | 
| + "tentat"          | 0.6957224      | 
| + "discrep"         | 0.696664       | 
| + "certain"         | 0.7051386      | 
| + "conj"            | 0.7002959      | 
| + "indefArt"        | 0.6993543      | 
| + "ppron"           | 0.7056766      | 
| + "differ"          | 0.705004       | 
| + "ipron"           | 0.7085015      | 
| + "plurPPron"       | 0.7072908      | 
| + "secondPPron"     | 0.7070218      | 
| + "singPPron"       | 0.708636       | 
| + "prep"            | 0.708636       | 
| + "nonflu"          | 0.700834       | 
| + "auxverb"         | 0.696933       | 
| + "filler"          | 0.6824052      | 
| + "pronoun"         | 0.7102502      | 
| + "thirdPPron"      | 0.7102502      | 
| + "period"          | 0.7102502      | 
| + "function_word"   | 0.7102502      | 


## Categorical Weak vs Strong Raw, Ordered by CSVs taken directly from original data: 

### Most to Least Important

| Feature             | Accuracy       |
| ----------------    | ------------   |
| + "swear"           | 0.6215291      | 
| + "auxverb"         | 0.6352225      | 
| + "exclamationmark" | 0.6279954      | 
| + "questionmark"    | 0.6456828      | 
| + "differ"          | 0.6620388      | 
| + "defArt"          | 0.6736402      | 
| + "ipron"           | 0.670407       | 
| + "conj"            | 0.6707874      | 
| + "discrep"         | 0.6778243      | 
| + "function_word"   | 0.6770635      | 
| + "certain"         | 0.6705972      | 
| + "thirdPPron"      | 0.6692659      | 
| + "secondPPron"     | 0.6696463      | 
| + "filler"          | 0.6713579      | 
| + "prep"            | 0.6719285      | 
| + "pronoun"         | 0.672499       | 
| + "period"          | 0.6825789      | 
| + "singPPron"       | 0.6854317      | 
| + "comma"           | 0.6823887      | 
| + "firstPPron"      | 0.6791556      | 
| + "indefArt"        | 0.675542       | 
| + "nonflu"          | 0.6774439      | 
| + "tentat"          | 0.6768733      | 
| + "ppron"           | 0.6744009      | 
| + "plurPPron"       | 0.6719285      | 


### Least to Most Important

| Feature             | Accuracy       |
| ----------------    | ------------   |
| + "plurPPron"       | 0.6719285      | 
| + "ppron"           | 0.6744009      | 
| + "tentat"          | 0.6768733      | 
| + "nonflu"          | 0.6774439      | 
| + "indefArt"        | 0.675542       | 
| + "firstPPron"      | 0.6791556      | 
| + "comma"           | 0.6823887      | 
| + "singPPron"       | 0.6854317      | 
| + "period"          | 0.6825789      | 
| + "pronoun"         | 0.6808672      | 
| + "prep"            | 0.6821986      | 
| + "filler"          | 0.6827691      | 
| + "secondPPron"     | 0.6808672      | 
| + "thirdPPron"      | 0.6793458      | 
| + "certain"         | 0.6789654      | 
| + "function_word"   | 0.678585       | 
| + "discrep"         | 0.678585       | 
| + "conj"            | 0.6738304      | 
| + "ipron"           | 0.6723089      | 
| + "defArt"          | 0.6726892      | 
| + "differ"          | 0.6620388      | 
| + "questionmark"    | 0.6456828      | 
| + "exclamationmark" | 0.6279954      | 
| + "auxverb"         | 0.6352225      | 
| + "swear"           | 0.6215291

## Categorical Weak vs Strong Raw, Ordered by CSVs Calculated from Model (Scaled) 

### Most to Least Important"

| Feature             | Accuracy       |
| ----------------    | ------------   |
| + "swear"           | 0.6215291      | 
| + "questionmark"    | 0.6215291      | 
| + "exclamationmark" | 0.6279954      | 
| + "discrep"         | 0.6515785      | 
| + "ipron"           | 0.6485356      | 
| + "conj"            | 0.667364       | 
| + "certain"         | 0.6700266      | 
| + "auxverb"         | 0.6686953      | 
| + "differ"          | 0.6723089      | 
| + "defArt"          | 0.6707874      | 
| + "period"          | 0.6740205      | 
| + "nonflu"          | 0.664321       | 
| + "singPPron"       | 0.6736402      | 
| + "prep"            | 0.6751617      | 
| + "firstPPron"      | 0.6721187      | 
| + "comma"           | 0.6757322      | 
| + "thirdPPron"      | 0.6821986      | 
| + "function_word"   | 0.681628       | 
| + "filler"          | 0.6827691      | 
| + "pronoun"         | 0.6829593      | 
| + "tentat"          | 0.6789654      | 
| + "indefArt"        | 0.67345        | 
| + "secondPPron"     | 0.6768733      | 
| + "plurPPron"       | 0.6713579      | 
| + "ppron"           | 0.6719285


### Least to Most Important"

| Feature             | Accuracy       |
| ----------------    | ------------   |
| + "ppron"           | 0.6719285      | 
| + "plurPPron"       | 0.6713579      | 
| + "secondPPron"     | 0.6768733      | 
| + "indefArt"        | 0.67345        | 
| + "tentat"          | 0.6789654      | 
| + "pronoun"         | 0.6829593      | 
| + "filler"          | 0.6827691      | 
| + "function_word"   | 0.681628       | 
| + "thirdPPron"      | 0.6821986      | 
| + "comma"           | 0.6879041      | 
| + "firstPPron"      | 0.6848612      | 
| + "prep"            | 0.6873336      | 
| + "singPPron"       | 0.6820084      | 
| + "nonflu"          | 0.6814378      | 
| + "period"          | 0.6802967      | 
| + "defArt"          | 0.6787752      | 
| + "differ"          | 0.6723089      | 
| + "auxverb"         | 0.6717383      | 
| + "certain"         | 0.6698364      | 
| + "conj"            | 0.664321       | 
| + "ipron"           | 0.6489159      | 
| + "discrep"         | 0.6515785      | 
| + "exclamationmark" | 0.6279954      | 
| + "questionmark"    | 0.6215291      | 
| + "swear"           | 0.6215291      | 
