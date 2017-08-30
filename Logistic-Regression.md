# "SWN_sum"
| Model| #Df |  LogLik | Df  | Chisq | Pr(>Chisq)
| --   | --  | --      | --  | ---   | ---       | 
| 1    | 150 |  -13542 |     |       |          
| 2    | 147 | -13543  | -3  | 2.7182|  0.4371

Model 1: stance ~ SWN_max
Model 2: stance ~ 1

Mod | #Df | LogLik  | Df | Chisq  | Pr(>Chisq)   
--  | --  | --      |--  | ------ |  ------
1   | 6   | -15691  |    |        |           
2   | 3   | -16306  |-3  | 1230.7 | < 2.2e-16 ***

# "SWN_num_wds"
Model |  #Df | LogLik | Df  | Chisq  |Pr(>Chisq)
--    | --   | ---    | --  | --     | --- 
1     | 150  | -13542 |     |        |       
2     | 147  | -13544 | -3  | 5.0312 |    0.1695

# "SWN_max"
Model | #Df | LogLik | Df |Chisq  | Pr(>Chisq)
--    | --  | --     | -- | --    | -- 
1     | 150 | -13542 |    |       |        
2     | 147 | -13544 | -3 | 4.231 | 0.2376

# "SWN_score_rate"
Model | #Df | LogLik  | Df | Chisq  | Pr(>Chisq)    
--    | --  | --      | -- | --     | -- 
1     | 150 |-13542   |    |        |          
2     | 147 | -13563  | -3 | 43.459 | 1.966e-09 ***

Model 1: stance ~ SWN_score_rate
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq |  Pr(>Chisq)  
--- | --- | -----  | -- | ----- | --------   
1   | 6   | -16052 |    |       |             
2   | 3   | -16306 | -3 | 508.66|  < 2.2e-16 ***

# "SWN_score_per_word"
Mod | #Df | LogLik  |Df  | Chisq  |Pr(>Chisq)    
--  | --  | --     | -- | --    | -- 
1   | 150 | -13542  |    |        |           
2   | 147 | -13557  | -3 | 30.953 | 8.698e-07 ***

Model 1: stance ~ SWN_score_per_word
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq | Pr(>Chisq) 
--  | --  | ---    | -- | ----  | ------    
1   | 6   | -16220 |    |       |             
2   | 3   | -16306 | -3 | 171.85|  < 2.2e-16 ***


# "SWN_mean_score"
Mod | #Df | LogLik | Df  | Chisq | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |       |        
2   | 147 | -13542 | -3  |1.4441 |    0.6952


Model 1: stance ~ SWN_mean_score
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)    
--  | --- | -----  | -- | -----  | ------ 
1   | 6   | -16084 |    |        |            
2   | 3   | -16306 | -3 | 445.18 | < 2.2e-16 ***


# "NORMS_C_sum"
Mod | #Df | LogLik |Df   | Chisq | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |       |        
2   | 147 | -13545 | -3  |6.2421 |    0.1004

# "NORMS_num_wd"
Mod | #Df | LogLik  |Df  | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | --   
1   | 150 | -13542  |    |        |         
2   | 147 | -13546  | -3 | 9.9428 |   0.01906 *


# "NORMS_max"
Mod | #Df | LogLik |Df  | Chisq   | Pr(>Chisq)
--  | --  | --     | --  | --    | --     
1   | 150 | -13542 |    |         |           
2   | 147 | -13553 | -3 | 22.666  | 4.739e-05 ***

Model 1: stance ~ NORMS_max
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq) 
--  | --  | ---    | -- | ----   | ---    
1   | 6   | -15566 |    |        |            
2   | 3   | -16306 |-3  | 1481.5 | < 2.2e-16 ***


# "NORMS_score_rate"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |        
2   | 147 | -13543 | -3 | 3.2328 | 0.3571

Model 1: stance ~ NORMS_score_rate
Model 2: stance ~ 1

Mod | #Df |  LogLik | Df  | Chisq  | Pr(>Chisq)    
--- | --  | -----   | --- | -----  | ------- 
1   | 6   | -16226  |     |        |          
2   | 3   | -16306  | -3  | 159.89 | < 2.2e-16 ***

# "NORMS_score_per_word"
Mod | #Df | LogLik | Df | Chisq   | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |         |        
2   | 147 | -13543 | -3 |  3.4681 | 0.3249

Model 1: stance ~ NORMS_score_per_word
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq | Pr(>Chisq)
--- | --- | -----  | -- | ----- | -------     
1   | 6   | -16224 |    |       |             
2   | 3   | -16306 |-3  | 163.72|  < 2.2e-16 ***


# "NORMS_mean_score"
Mod |  #Df | LogLik | Df  | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150  | -13542 |     |        |       
2   | 147  | -13543 | -3  |2.7066  | 0.4391

Model 1: stance ~ NORMS_mean_score
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)   
--- | --  | ----   | -- | ----   | ------  
1   | 6   | -15715 |    |        |             
2   | 3   |-16306  | -3 | 1183.1 |  < 2.2e-16 ***


# "EvalLex_sum"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |        
2   | 147 | -13542 | -3 | 0.6847 | 0.8768

# "EvalLex_num_wd"
Mod | #Df  | LogLik |Df  |Chisq | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150  | -13542 |    |      |         
2   | 150  | -13542 | 0  | 0    | 1

# "EvalLex_max"
Mod | #Df | LogLik | Df  | Chisq   | Pr(>Chisq)
--  | --  | --     | --  | --      | -- 
1   | 150 | -13542 |     |         |      
2   | 147 | -13542 | -3  | 0.8929  |    0.8271

Model 1: stance ~ EvalLex_max
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)  
--- | --- | ----   | ---| -----  | --------   
1   | 6   | -16213 |    |        |            
2   | 3   | -16306 | -3 | 185.72 | < 2.2e-16 ***


# "EvalLex_score_rate"
Mod |   #Df| LogLik  | Df | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150  | -13542  |    |        |      
2   | 150  | -13542  | 0  | 0      | 1

Model 1: stance ~ EvalLex_score_rate
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq | Pr(>Chisq) 
--- | --  | ----   | -- | ----- | --------    
1   | 3   | -16306 |    |       |            
2   | 3   | -16306 | 0  | 0     | < 2.2e-16 ***

# "EvalLex_score_per_word"
Mod | #Df | LogLik | Df  |Chisq   | Pr(>Chisq)   
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |          
2   | 147 | -13549 | -3  | 15.756 |  0.001273 **

Model 1: stance ~ EvalLex_score_per_word
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--- | --  | -----  | -- | -----  | -------     
1   | 6   | -16235 |    |        |             
2   | 3   | -16306 | -3 | 141.76 |  < 2.2e-16 ***


# "EvalLex_mean_score"
Mod | #Df  | LogLik |  Df | Chisq | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150  | -13542 |     |       |        
2   | 150  | -13542 |  0  | 0     |      1

Model 1: stance ~ EvalLex_mean_score
Model 2: stance ~ 1

Mod | #Df |  LogLik | Df | Chisq | Pr(>Chisq)
--  | --  | -----   | -- | ----  | -------     
1   | 3   | -16306  |    |       |           
2   | 3   | -16306  | 0  | 0     | < 2.2e-16 ***


# "NRC_sum"
Mod | #Df | LogLik | Df  | Chisq | Pr(>Chisq)  
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |       |          
2   | 147 | -13545 | -3  | 6.735 | 0.08084 .

# "NRC_num_wds"
Mod | #Df | LogLik | Df  | Chisq | Pr(>Chisq)  
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |       |          
2   | 147 | -13546 |-3   | 8.2094| 0.04188 *

# "NRC_max"
Mod | #Df  | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150  | -13542 |    |        |        
2   | 147  | -13544 | -3 | 4.1945 | 0.2412

Model 1: stance ~ NRC_max
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --- | ----   | -- | ----   | -------     
1   | 6   | -16000 |    |        |            
2   | 3   | -16306 | -3 | 612.09 |   < 2.2e-16 ***


# "NRC_score_rate"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |       
2   | 147 | -13543 | -3  | 3.7188 | 0.2935

Model 1: stance ~ NRC_score_rate
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq | Pr(>Chisq)  
--  | --  | -----  | -- | ----  | -------   
1   | 6   | -16286 |    |       |            
2   | 3   | -16306 | -3 | 40.98 |  6.603e-09 ***

# "NRC_score_per_word"
Mod |  #Df | LogLik | Df  | Chisq | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150  | -13542 |     |       |       
2   | 147  | -13543 | -3  | 2.727 | 0.4357

Model 1: stance ~ NRC_score_per_word
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  |  Pr(>Chisq) 
--- | --- | -----  | -- | -----  | ---------    
1   | 6   | -16282 |    |        |            
2   | 3   | -16306 | -3 | 49.177 | 1.196e-10 ***

# "NRC_mean_score"
Mod | #Df | LogLik  | Df  | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542  |     |        |       
2   | 147 | -13544  | -3  | 5.7802 |    0.1228

Model 1: stance ~ NRC_mean_score
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)  
--  | --- | ----   | -- | -----  | --------   
1   | 6   | -16016 |    |        |            
2   | 3   | -16306 | -3 |  580.69| < 2.2e-16 ***


# "Emo_sum"
Mod | #Df | LogLik  | Df | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542  |    |        |       
2   | 147 | -13543  | -3 | 2.1699 | 0.5379

# "EMO_num_wds"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |       
2   | 147 | -13544 | -3  | 5.2429 | 0.1549

# "EMO_max"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |         
2   | 147 | -13544 | -3 | 4.4895 | 0.2132


Model 1: stance ~ EMO_max
Model 2: stance ~ 1

Mod | #Df |LogLik  | Df  | Chisq  | Pr(>Chisq)  
--  | --  | ----   | --- | ----   | ---------   
1   | 6   | -15526 |     |        |            
2   | 3   | -16306 | -3  | 1561.5 |  < 2.2e-16 ***


# "EMO_score_rate"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | --    
1   | 150 | -13542 |    |        |            
2   | 147 | -13548 | -3 | 13.585 |  0.003528 **

Model 1: stance ~ EMO_score_rate
Model 2: stance ~ 1

Mod | #Df | LogLik |  Df  | Chisq  | Pr(>Chisq)   
--- | --- | -----  | ---- | -----  | -------  
1   | 6   | -16180 |      |        |          
2   | 3   | -16306 | -3   | 251.54 | < 2.2e-16 ***

# "EMO_score_per_word"
Mod | #Df | LogLik | Df | Chisq | Pr(>Chisq)  
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |       |           
2   | 147 | -13546 | -3 | 8.8551| 0.03128 *

Model 1: stance ~ EMO_score_per_word
Model 2: stance ~ 1

Mod | #Df |  LogLik | Df | Chisq  | Pr(>Chisq)  
--  | --- | ------  | -- | -----  | ------   
1   | 6   | -16208  |    |        |           
2   | 3   | -16306  | -3 | 196.39 | < 2.2e-16 ***

# "EMO_mean_score"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |       
2   | 147 | -13543 | -3 | 2.2942 | 0.5136

Model 1: stance ~ EMO_mean_score
Model 2: stance ~ 1

Mod | #Df | LogLik  | Df | Chisq  | Pr(>Chisq)   
--  | --  | ----    | -- | ----   | ------  
1   | 6   | -15922  |    |        |            
2   | 3   | -16306  | -3 | 768.13 | < 2.2e-16 ***


# "SUBJ_strongmarkers"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |            
2   | 150 | -13542 | 0  | 0.0081 | < 2.2e-16 ***

# "SUBJ_weakmarkers"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |            
2   | 150 | -13542 | 0  | 0.0015 |  < 2.2e-16 ***

# "SUBJ_totmarkers"
Mod | #Df  | LogLik | Df | Chisq | Pr(>Chisq) 
--  | --  | --     | --  | --    | --    
1   | 150  | -13542 |    |       |             
2   | 150  | -13542 | 0  | 0.0083| < 2.2e-16 ***

# "SUBJ_proportion"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |        
2   | 147 | -13561 | -3  | 38.23  | 2.526e-08 ***

Model 1: stance ~ SUBJ_proportion
Model 2: stance ~ 1

Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)   
--  | --  | ----   | --  | -----  | --------  
1   | 6   | -15955 |     |        |           
2   | 3   | -16306 | -3  | 702.14 |  < 2.2e-16 ***

# "SUBJ_prop_strong"
Mod | #Df | LogLik | Df | Chisq | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |       |             
2   | 147 | -13576 | -3 | 68.533| 8.799e-15 ***

Model 1: stance ~ SUBJ_prop_strong
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)   
--  | --  | ----   | -- | -----  | -------  
1   | 6   | -15951 |    |        |            
2   | 3   | -16306 | -3 | 711.04 |  < 2.2e-16 ***

# "SUBJ_prop_weak"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |            
2   | 147 | -13562 | -3 | 41.055 | 6.365e-09 ***

Model 1: stance ~ SUBJ_prop_weak
Model 2: stance ~ 1

Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)  
--  | --  | -----  | --- | -----  | -------   
1   | 6   | -15842 |     |        |            
2   | 3   | -16306 | -3  | 928.35 |  < 2.2e-16 ***

# "argLex"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)  
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |          
2   | 147 | -13547 | -3 | 10.987 | 0.0118 *

# "argLex_prop"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)   
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |          
2   | 147 | -13549 | -3  | 14.888 | 0.001915 **

Model 1: stance ~ argLex_prop
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --  | -----  | -- | -----  | -------     
1   | 6   | -16251 |    |        |             
2   | 3   | -16306 | -3 | 111.09 |  < 2.2e-16 ***

# "argLex_intensifiers"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)   
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |           
2   | 147 | -13548 | -3 | 13.887 | 0.003063 **

# "argLex_intensifiers_prop"
Mod | #Df | LogLik | Df | Chisq | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |       |          
2   | 147 | -13544 |-3  |5.9142 | 0.1159

Model 1: stance ~ argLex_intensifiers_prop
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)    
--  | --  | -----  | -- | -----  | ------- 
1   | 6   | -16284 |    |        |             
2   | 3   | -16306 | -3 | 44.338 |  1.279e-09 ***

# "opLex"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |             
2   | 150 | -13542 | 0  | 0.0133 | < 2.2e-16 ***

# "opLex_prop"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |            
2   | 150 | -13542 | 0  | 0.0186 | < 2.2e-16 ***

Model 1: stance ~ opLex_prop
Model 2: stance ~ 1

Mod | #Df |  LogLik | Df  | Chisq  | Pr(>Chisq) 
--  | --  | ------  | --  | ------ | --------    
1   | 6   | -16256  |     |        |           
2   | 3   | -16306  | -3  | 101.49 |  < 2.2e-16 ***

# "opLex_pos"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |       
2   | 147 | -13543 | -3  | 3.6568 | 0.301

# "opLex_pos_prop"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq) 
--  | --  | --     | --  | --    | --  
1   | 150 | -13542 |     |        |          
2   | 147 | -13546 | -3  | 8.7977 | 0.0321 *

Model 1: stance ~ opLex_pos_prop
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)  
--  | --- | ----   | -- | ------ | --------   
1   | 6   | -16236 |    |        |             
2   | 3   | -16306 | -3 | 139.98 |  < 2.2e-16 ***

# "opLex_neg"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |             
2   | 150 | -13542 | 0  | 0.0133 | < 2.2e-16 ***

# "opLex_neg_prop"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |            
2   | 150 | -13542 | 0  | 0.0186 | < 2.2e-16 ***

Model 1: stance ~ opLex_neg_prop
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)  
--  | --  | -----  | ---| ------ | --------   
1   | 6   | -16256 |    |        |              
2   | 3   | -16306 | -3 | 101.49 | < 2.2e-16 ***

# "effectLex"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)   
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |          
2   | 147 | -13549 | -3  | 15.903 | 0.001187 **

# "effectLex_prop"
Mod | #Df | LogLik |Df  | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |             
2   | 147 | -13557 | -3 | 31.786 | 5.806e-07 ***

Model 1: stance ~ effectLex_prop
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  |  Pr(>Chisq) 
--  | --  | ----   | -- | -----  | --------   
1   | 6   | -16300 |    |        |           
2   | 3   | -16306 | -3 | 13.248 |  0.004129 **

# "effectLex_pos"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |        
2   | 147 | -13542 | -3 | 1.1877 | 0.756

# "effectLex_pos_prop"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)   
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |            
2   | 147 | -13549 | -3  | 15.632 | 0.001349 **

Model 1: stance ~ effectLex_pos_prop
Model 2: stance ~ 1

Mod | #Df | LogLik | Df  | Chisq   | Pr(>Chisq) 
--  | --  | -----  | --- | ------  | --------    
1   | 6   | -16259 |     |         |            
2   | 3   | -16306 | -3  | 93.862  | < 2.2e-16 ***

# "effectLex_neg"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |        
2   | 147 | -13544 | -3  | 4.7253 | 0.193

# "effectLex_neg_prop"
Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)   
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |    |        |            
2   | 147 | -13549 | -3 | 14.233 | 0.002605 **

Model 1: stance ~ effectLex_neg_prop
Model 2: stance ~ 1

Mod | #Df | LogLik  | Df | Chisq  | Pr(>Chisq)   
--  | --  | ------  | -- | -----  | -------  
1   | 6   | -16252  |    |        |             
2   | 3   | -16306  | -3 | 108.46 |  < 2.2e-16 ***

# "totalSubj"
Mod |  #Df | LogLik | Df | Chisq   | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150  | -13542 |    |         |             
2   | 147  | -13576 | -3 |  69.061 | 6.781e-15 ***


# "totalSubj_prop"
Mod | #Df | LogLik | Df  | Chisq  | Pr(>Chisq)
--  | --  | --     | --  | --    | -- 
1   | 150 | -13542 |     |        |          
2   | 147 | -13543 | -3  | 3.8666 | 0.2762

Model 1: stance ~ totalSubj_prop
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq  | Pr(>Chisq)
--  | --  | -----  | -- | -----  | ------     
1   | 6   | -16052 |    |        |            
2   | 3   | -16306 | -3 | 508.71 | < 2.2e-16 ***

# "totwds"
Mod |  #Df | LogLik | Df  | Chisq  | Pr(>Chisq)    
--  | --  | --     | --  | --    | -- 
1   | 150  | -13542 |     |        |           
2   | 147  | -13554 | -3  | 24.988 | 1.553e-05 ***

Model 1: stance ~ totwds
Model 2: stance ~ 1

Mod | #Df | LogLik | Df | Chisq | Pr(>Chisq)  
--  | --  | -----  | -- | ----- | ---------   
1   | 6   | -14906 |    |       |              
2   | 3   | -16306 | -3 | 2800.9|  < 2.2e-16 ***