1. Train entire data set 
- use 'tune' function to find optimal values 

     MODEL_tune <- tune(svm, stance ~., data=RAW_DATA[, c(3, 16:39)], ranges = list(gamma = 2^(-1), cost = 2^(-2:10))

- Use these values to train a model:

     MODEL <- svm(stance ~., data = RAW_DATA[, c(3, 16:39)], kernel = "radial", cost = COST, gamma = GAMMA)

2. Extract Support Vectors from this model
- Using this function to grab original entries from data:

     model_SV <- RAW_DATA[MODEL$index,]

3. Train a model using these Support Vectors as your training data 

4. Save the model trained on the Support Vectors

     write.svm(MODEL, svm.file="MODEL.model")

5. Run csvm_calc.py on the models to get the weighted feature list. 

