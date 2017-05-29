Greedy algorithm that chooses path through feature set by finding the remaining feature that yields top accuracy.

Highest Accuracy is in bold.

# Categorical Stance vs None 3I as train
6B baseline: 0.7099812

| Feature Category  | Accuracy   | 
| -------------     | --------   | 
| **conj**          | **0.756945546912208**
| + discrep         | 0.753215312452716
| + filler          | 0.734304595974767
| + swear           | 0.736885471024444
| + thirdPPron      | 0.734766514806378
| + function_word   | 0.712987012987013
| + certain         | 0.74830146942645
| + differ          | 0.745068493150685
| + period          | 0.744386118401866
| + indefArt        | 0.747695694043197
| + secondPPron     | 0.747906439503321
| + questionmark    | 0.741171582883257
| + defArt          | 0.739842328684051
| + tentat          | 0.737212643678161
| + pronoun         | 0.740750853242321
| + nonflu          | 0.751751313485114
| + prep            | 0.746582390122005
| + plurPPron       | 0.742044288018771
| + singPPron       | 0.741504336698422
| + ppron           | 0.737653397186471
| + firstPPron      | 0.733555767397521
| + comma           | 0.741474311243485
| + exclamationmark | 0.745788882650196
| + auxverb         | 0.748495451364591
| + ipron           | 0.740889603429796


# Categorical Stance vs None 6B as train
3I Baseline: 0.7456303

| Feature Category  | Accuracy            | 
| -------------     | --------            | 
| indefArt          | 0.755633596722271
| **+ defArt**      | **0.769872572815534**
| + nonflu          | 0.751903269144648
| + exclamationmark | 0.750921942224954
| + filler          | 0.736368994989685
| + comma           | 0.730182031708749
| + function_word   | 0.737181283272625
| + certain         | 0.753514938488576
| + firstPPron      | 0.75809551973976
| + ppron           | 0.763621005209067
| + differ          | 0.757298996855817
| + swear           | 0.757364105678712
| + auxverb         | 0.755218216318786
| + singPPron       | 0.755032056060832
| + pronoun         | 0.731734085920351
| + prep            | 0.747663551401869
| + tentat          | 0.744524452445245
| plurPPron         | 0.746295464750786
| + questionmark    | 0.756491125128356
| + period          | 0.746599645180367
| + discrep         | 0.744101080834221
| + thirdPPron      | 0.732888383981823
| + conj            | 0.751977316818385
| + secondPPron     | 0.750268281465583
| + ipron           | 0.746071746219982



# Categorical Weak vs Strong 3I as train
6B baseline: 0.6181057

| Feature Category  | Accuracy            | 
| -------------     | --------            | 
| questionmark      | 0.790380932113216
| + indefArt        | 0.783222591362126
| **+ swear**       | **0.791504206854094**
| + thirdPPron      | 0.777022853613342
| + nonflu          | 0.782121767460802
| + filler          | 0.775744167337088
| + exclamationmark | 0.776586620926244
| + certain         | 0.766110767963764
| + secondPPron     | 0.780012440389799
| + period          | 0.769532055246341
| + discrep         | 0.74814368854104
| + pronoun         | 0.764854083560781
| + function_word   | 0.755711051656719
| + singPPron       | 0.757802999594649
| + defArt          | 0.760033977489913
| + plurPPron       | 0.762837698494535
| + differ          | 0.750162654521796
| + prep            | 0.760342666109486
| + firstPPron      | 0.764681555004136
| + auxverb         | 0.761499148211244
| + tentat          | 0.749413145539906
| + ipron           | 0.744565217391304
| + ppron           | 0.743720732226479
| + conj            | 0.745341614906832
| + comma           | 0.7420223787816



# Categorical Weak vs Strong 6B as train
3I Baseline: 0.7773899

| Feature Category  | Accuracy            | 
| -------------     | --------            | 
| nonflu            | 0.815175097276265
| **+ function_word**   | **0.816055974958571**
| + swear           | 0.808900999091735
| + filler          | 0.816151202749141
| + thirdPPron      | 0.807846889952153
| + ppron           | 0.795423956931359
| + certain         | 0.772783251231527
| + pronoun         | 0.779596497906357
| + exclamationmark | 0.772109476819959
| + indefArt        | 0.774093904448105
| + secondPPron     | 0.771117705242334
| + period          | 0.774800572714257
| + singPPron       | 0.759558372520957
| + conj            | 0.763352826510721
| + firstPPron      | 0.763020833333333
| + differ          | 0.763968072976055
| + comma           | 0.768637048192771
| + prep            | 0.761507861337374
| + questionmark    | 0.756231003039514
| + plurPPron       | 0.74853683148335
| + discrep         | 0.755679553607015
| + tentat          | 0.749902761571373
| + auxverb         | 0.742197843767732
| + defArt          | 0.750092764378479
| + ipron           | 0.7324892791505
