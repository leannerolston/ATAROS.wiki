# Stance vs. None 
label 2 1 

Input labels were 0 and 1.  1 came first.  If it added 1 to each for indexing, then 2 == 1, and 1 == 0.  

rank > 0 == 1, rank < 0 == 2.

| Feature        | Score             |
| -------        | -----             |  
| discrep        |222.96870164507507 |
| tentat         |112.22378778076668 |
| prep           |106.39618790603951 |
| period         |102.32934095819898 |
| comma          |52.10843525831244  |
| defArt         |50.60787759426039  |
| pronoun        |49.332028044503815 |
| ipron          |48.135531716773585 |
| 1stPPron       |47.801324934430056 |
| certain        |36.534559803278285 |
| function       |26.19946064023786  |
| ppron          |25.47249887595499  |
| filler         |19.706849582004086 |
| conj           |19.356271887125498 |
| plurPPron      |16.249459867737833 |
| singPPron      |14.874902615543816 |
| swear          |12.17091930382359  |
| differ         |3.88594849302362   |
| 2ndPPron       |-5.471566308997566 |
| questionmark   |-13.415336062889498|
| exclamationmark|-14.42463991351614 |
| indefArt       |-32.443986981488635|
| nonflu         |-61.00341925250558 |
| 3rdPPron       |-88.08948835199217 |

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