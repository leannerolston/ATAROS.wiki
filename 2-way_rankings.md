# Stance vs. None 
label 2 1 

Input labels were 0 and 1.  1 came first.  If it added 1 to each for indexing, then 2 == 1, and 1 == 0.  

rank > 0 == 1, rank < 0 == 2.

| Feature         | Score              |
| -------         | -----              |  
| discrep         | 156.7482038735554  |
| prep            | 90.87990682269859  |
| period          | 90.13481216736729  |
| defArt          | 63.74287125310975  |
| tentat          | 61.816593265151916 |
| ipron           | 54.24314778112938  |
| comma           | 48.55788279979885  |
| exclamationmark | 42.067266987741945 |
| 1stPPron        | 41.24050190735095  |
| differ          | 41.03006537038102  |
| certain         | 40.74096086130815  |
| pronoun         | 40.37293547163632  |
| conj            | 38.538082676566034 |
| plurPPron       | 30.017293496067406 |
| swear           | 29.114625609814908 |
| function        | 25.96908723155304  |
| ppron           | 23.32675462529395  |
| singPPron       | 19.332234079877825 | 
| indefArt        | 14.204474617671297 |
| 2ndPPron        | 6.462751020054839  |
| filler          | 2.679371771398767  |
| 3rdPPron        | -17.0665388307691  |
| nonflu          | -48.106322095553814|
| questionmark    | -65.1766515979987  |


# Strong vs. Weak 

label 1 2

This matches the input labels, so do I assume:

f(x) > 0 == 1, and f(x) < 0 == 2? 

| Feature        | Score              |
| -------        | -----              |  
| questionmark   |122.17088962882386  |
| prep           | 0                  | 
| conj           | 0                  | 
| filler         | 0                  | 
| nonflu         | 0                  |
| swear          | 0                  |
| tentat         | 0                  | 
| differ         | 0                  | 
| discrep        | 0                  | 
| certain        | 0                  |
| function       | -28.80479094242378 |
| pronoun        | -33.283192600394855|
| 1stPPron       | -39.71628338702504 |
| comma          | -44.94749939255409 | 
| ppron          | -48.56006367607773 | 
| singPPron      | -51.13898292402775 |
| 2ndPPron       | -52.040836392932604|
| period         | -60.58947996909939 | 
| plurPPron      | -73.61679023161862 | 
| defArt         | -80.98806605915537 | 
| ipron          | -83.97721636279411 | 
| indefArt       | -88.78513080288207 | 
| 3rdPPron       | -149.71319061929424|
| exclamationmark|-163.26551477105167 | 