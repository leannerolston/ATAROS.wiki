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

| Feature         | Score              |
| -------         | -----              |  
| questionmark    | 356.85874724084687 |
| filler          | 37.490773680000004 |
| tentat          | 11.158368277646854 |
| function        | -44.45735617269995 |
| nonflu          | -82.03954174435367 |
| pronoun         | -125.89627248091092|
| comma           | -126.05712374753374|
| 1stPPron        | -136.7342206696709 |
| 2ndPPron        | -155.9368202312673 |
| swear           | -163.3562952024951 |
| discrep         | -165.14068862561166|
| period          | -175.6102139387158 |
| ppron           | -177.27662259682427|
| prep            | -178.40534963366144|
| singPPron       | -184.84746051860284|
| certain         | -189.43992787169338|
| plurPPron       | -212.01767854849038|
| conj            | -225.09130985359042|
| ipron           | -230.14423206232013|
| defArt          | -241.82010079630516|
| indefArt        | -248.1414790029832 |
| exclamationmark | -259.67850691920995|
| differ          | -322.22635285441663|
| 3rdPPron        | -344.6660783772316 |
