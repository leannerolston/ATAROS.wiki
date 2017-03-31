# Model 1 

All features.  Untuned defaults for Gamma & Cost 

| Model                  | Gamma | Cost | Error      | 
| ---------------------- | ----- | ---- | ---------  |
| 3-way                  | 0.5   | 1    | 0.3303908  |
| 2-way (stance vs.none) | 0.5   | 1    | 0.08587009 |
| 2-way (weak vs. strong)| 0.5   | 1    | ?          | 

# Model 2a  

All features.  Fixed Gamma (2^(-10)).  Tuned cost.  

| Model                  | Gamma        | Cost | Error      |
|----------------------- | -----        | ---- | ---------- |
| 3-way                  | 0.0009765625 | 128  | 0.2413795  | 
| 2-way (stance vs.none) | 0.0009765625 | 8192 | 0.05580093 |
| 2-way (weak vs. strong)| 0.0009765625 | 1024 | 0.2629774  |

# Model 2b  

All features.  Fixed Gamma (2^(-1)).  Tuned cost.  

| Model                  | Gamma | Cost | Error      | CSV Model | Gamma | Cost | Error     | 
|----------------------- | ----- | ---- | ---------- | --------- |------ | -----|-------    |
| 3-way                  | 0.5   | 2    | 0.3246318  |           | 0.5   | 0.25 | 0.5543135 | 
| 2-way (stance vs.none) | 0.5   | 2    | 0.08407491 |           | 0.5   | 0.25 | 0.2844781 | 
| 2-way (weak vs. strong)| 0.5   | 2    | 0.3324013  |

# Model 3 

Fine annotations removed.  Fixed Gamma (2^(-1)).  Tuned cost  

| Model                  | Gamma | Cost | Error      |
|----------------------- | ----- | ---- | ---------- |
| 3-way                  | 0.5   | 2    | 0.441842   | 
| 2-way (stance vs.none) | 0.5   | 0.5  | 0.2204358  | 
| 2-way (weak vs. strong)| 0.5   | 2    | 0.2991394  |



| Big-asses heading | 
| ------------------|
| 1 | 2 | 3|    4   | 