1. Train entire data set 
- use 'tune' function to find optimal values 
- binary_tune_2 <- tune(svm, stance ~., data=fine_annotated_binary_features[, 3:39], ranges = list(gamma = 2^(-1), cost = 2^(-2:10))

2. Extract Support Vectors from this model
- Using this function to grab original entries from data:
-- binary_tune_2_SV <- fine_annotated_binary_features[binary_tune_2$best.model$index,]
- Taking original Support Vectors from file. 

3. Train a model of these Support Vectors 
- binary_tune_2_SV_tune_SupportVectors <- tune(svm, stance ~., data = binary_tune_2_SV[,3:39], ranges = list(gamma = 2^(-1), cost = 2^(-2:10))

4. Save the model trained on the Support Vectors
- write.svm(binary_tune_2_SV_tune_SupportVectors$best.model, svm.file="/Users/rolston/Desktop/ATAROS/models/binary_tune_2_SV.model")

5. Run csvm_calc.py on the models to get the weighted feature list. 

