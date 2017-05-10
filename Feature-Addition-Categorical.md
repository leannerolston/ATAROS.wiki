# Feature Addition

Using the ordering derived from Combinatorial Support Vectors to Add/remove features.

## Categorical Stance vs None 

#### Forward - Highest to Lowest Ranked Feature 

| Feature           | Accuracy 3I | Feature             | Accuracy 6B | 
| -----------       | ----------- | -----------         | ----------- | 
| thirdPPron        | 0.7428274   | function_word       | 0.6979321   | 
| + discrep         | 0.7494901   | + nonflu            | 0.7090287   | 
| + period          | 0.7496411   | + questionmark      | 0.7013393   | 
| + singPPron       | 0.743168    | + period            | 0.7051546   | 
| + auxverb         | 0.7404553   | + comma             | 0.7171758   | 
| + swear           | 0.7354282   | + conj              | 0.7108009   | 
| + filler          | 0.7436286   | + firstPPron        | 0.692411    | 
| + comma           | 0.7478016   | + discrep           | 0.6938093   | 
| + nonflu          | 0.7412313   | + swear             | 0.7071554   | 
| + ppron           | 0.7351642   | + singPPron         | 0.6953115   | 
| + secondPPron     | 0.7455206   | + auxverb           | 0.6895156   | 
| + firstPPron      | 0.7305877   | + exclamationmark   | 0.6997023   | 
| + differ          | 0.7396105   | + ipron             | 0.7087601   | 
| + function_word   | 0.7405287   | + thirdPPron        | 0.7079392   | 
| + ipron           | 0.7374185   | + prep              | 0.6948251   | 
| + prep            | *0.7517176  | + secondPPron       | 0.7043198   | 
| + indefArt        | 0.7509411   | + tentat            | 0.7013681   | 
| + plurPPron       | 0.7477278   | + plurPPron         | 0.7077026   | 
| + pronoun         | 0.7449133   | + indefArt          | 0.7229683   | 
| + questionmark    | 0.7258142   | + defArt            | *0.7298966  | 
| + tentat          | 0.7469705   | + certain           | 0.6989624   | 
| + certain         | 0.7253824   | + differ            | 0.6944111   | 
| + conj            | 0.7337526   | + pronoun           | 0.7169864   | 
| + exclamationmark | 0.7279749   | + ppron             | 0.7173001   | 
| + defArt          | 0.7380633   | + filler            | 0.7161282   | 


#### Backward - Lowest to Highest Ranked Feature 

| Feature             | Accuracy 3I | Feature             | Accuracy 6B | 
| -----------         | ----------- | -----------         | ----------- | 
| defArt              | 0.7508743   | filler              | 0.7289756   | 
| + exclamationmark   | 0.7537744   | + ppron             | 0.7164057   | 
| + conj              | 0.7454115   | + pronoun           | 0.7204395   | 
| + certain           | 0.7528772   | + differ            | 0.7182744   | 
| + tentat            | 0.7525355   | + certain           | 0.695754    | 
| + questionmark      | 0.7513607   | + defArt            | 0.7173057   | 
| + pronoun           | 0.7361111   | + indefArt          | 0.709498    | 
| + plurPPron         | 0.7508453   | + plurPPron         | 0.712423    | 
| + indefArt          | 0.7481786   | + tentat            | 0.7311814   | 
| + prep              | 0.7352292   | + secondPPron       | 0.7043539   | 
| + ipron             | 0.7453393   | + prep              | 0.7235994   | 
| + function_word     | 0.7540963   | + thirdPPron        | 0.7164074   | 
| + differ            | 0.7541436   | + ipron             | 0.716571    | 
| + firstPPron        | 0.7556048   | + exclamationmark   | 0.7133952   | 
| + secondPPron       | 0.7269511   | + auxverb           | 0.7152521   | 
| + ppron             | 0.7304444   | + singPPron         | 0.7229602   | 
| + nonflu            | 0.7306244   | + swear             | 0.7035169   | 
| + comma             | 0.7451666   | + discrep           | 0.6989219   | 
| + filler            | 0.7554653   | + firstPPron        | 0.6968372   | 
| + swear             | 0.7476119   | + conj              | 0.6971255   | 
| + auxverb           | 0.7329579   | + comma             | 0.6916699   | 
| + singPPron         | 0.7523052   | + period            | 0.7050426   | 
| + period            | 0.7463432   | + questionmark      | 0.7129683   | 
| + discrep           | 0.7498811   | + nonflu            | 0.7096689   | 
| + thirdPPron        | 0.7452205   | + function_word     | 0.6954138   | 


## Categorical Weak vs Strong 

#### Forward - Highest to Lowest Ranked Feature 

| Feature             | Accuracy 3I | Feature             | Accuracy 6B | 
| -----------         | ----------- | -----------         | ----------- | 
| swear               | 0.6294107   | swear               | 0.6565849   | 
| + auxverb           | 0.6402427   | + auxverb           | 0.6485816   | 
| + differ            | 0.6307526   | + differ            | 0.6609055   | 
| + function_word     | 0.6193662   | + function_word     | 0.6367241   | 
| + certain           | 0.6299308   | + certain           | 0.6516458   | 
| + indefArt          | 0.6275121   | + indefArt          | 0.6254174   | 
| + discrep           | 0.6321662   | + discrep           | 0.6527802   | 
| + questionmark      | 0.6408124   | + questionmark      | 0.6559701   | 
| + defArt            | 0.6262313   | + defArt            | 0.646265    | 
| + ipron             | 0.6340186   | + ipron             | 0.659757    | 
| + prep              | 0.6469819   | + prep              | 0.6506584   | 
| + filler            | 0.6389429   | + filler            | 0.6422372   | 
| + thirdPPron        | 0.656444    | + thirdPPron        | 0.6352722   | 
| + period            | 0.6548739   | + period            | 0.652095    | 
| + conj              | 0.6402783   | + conj              | 0.6398978   | 
| + secondPPron       | 0.6544857   | + secondPPron       | 0.6487674   | 
| + plurPPron         | *0.6894608  | + plurPPron         | 0.6262488   | 
| + nonflu            | 0.6364577   | + nonflu            | 0.6555829   | 
| + exclamationmark   | 0.6443299   | + exclamationmark   | 0.649296    | 
| + comma             | 0.6519078   | + comma             | 0.6210588   | 
| + pronoun           | 0.642765    | + pronoun           | 0.6313821   | 
| + ppron             | 0.6277525   | + ppron             | 0.6281233   | 
| + firstPPron        | 0.6413618   | + firstPPron        | 0.6386364   | 
| + tentat            | 0.6588862   | + tentat            | 0.6559669   | 
| + singPPron         | 0.6677716   | + singPPron         | *0.6610526   | 



#### Backward - Lowest to Highest Ranked Feature 

| Feature             |  Accuracy 3I | Feature            | Accuracy 6B | 
| -----------         | ----------- | -----------         | ----------- | 
| singPPron           | 0.6750275   | singPPron           | 0.6613147   | 
| + tentat            | 0.6417828   | + tentat            | 0.6668037   | 
| + firstPPron        | 0.6814474   | + firstPPron        | 0.6429896   | 
| + ppron             | 0.6200491   | + ppron             | 0.644329    | 
| + pronoun           | 0.6622529   | + pronoun           | 0.649937    | 
| + comma             | 0.6453477   | + comma             | 0.6472432   | 
| + exclamationmark   | 0.6427435   | + exclamationmark   | 0.640665    | 
| + nonflu            | 0.6365057   | + nonflu            | 0.6323005   | 
| + plurPPron         | 0.6376567   | + plurPPron         | 0.6561594   | 
| + secondPPron       | 0.635058    | + secondPPron       | 0.6726365   | 
| + conj              | 0.6611344   | + conj              | 0.6555719   | 
| + period            | 0.6448257   | + period            | 0.6259361   | 
| + thirdPPron        | 0.658073    | + thirdPPron        | 0.6699757   | 
| + filler            | 0.6735905   | + filler            | 0.6635684   | 
| + prep              | 0.6611134   | + prep              | 0.6265881   | 
| + ipron             | 0.6655462   | + ipron             | 0.6336756   | 
| + defArt            | 0.6531906   | + defArt            | 0.6378542   | 
| + questionmark      | 0.663003    | + questionmark      | 0.6352671   | 
| + discrep           | 0.65122     | + discrep           | 0.6448013   | 
| + indefArt          | 0.6470067   | + indefArt          | 0.6456356   | 
| + certain           | 0.6399181   | + certain           | 0.6283866   | 
| + function_word     | 0.6510513   | + function_word     | 0.6847121   | 
| + differ            | 0.6270826   | + differ            | 0.6415179   | 
| + auxverb           | 0.6469574   | + auxverb           | 0.6491904   | 
| + swear             | 0.6643082   | + swear             | 0.6525454   | 
