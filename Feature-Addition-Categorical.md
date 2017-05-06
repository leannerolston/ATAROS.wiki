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
| + "ppron"           | 0.6719285      | 