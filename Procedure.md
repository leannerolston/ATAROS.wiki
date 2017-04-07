1. Use the 'tune' function to find the optimal values for cost and gamma:
     
     MODEL_tune <- tune(svm, stance ~., data=RAW_DATA[, c(3, 16:39)], ranges = list(gamma = 2^(-2:10), cost = 2^(-2:10))

2. Use these values to train a model:

     MODEL <- svm(stance ~., data = RAW_DATA[, c(3, 16:39)], kernel = "radial", cost = COST, gamma = GAMMA)

3. Extract Support Vectors from this model
- Using this function to grab original entries from data:

     model_SV <- RAW_DATA[MODEL$index,]

4. Train a model using these Support Vectors as your training data 

5. Save the model trained on the Support Vectors

     write.svm(MODEL, svm.file="MODEL.model")

6. Run csvm_calc.py on the models to get the weighted feature list. 
