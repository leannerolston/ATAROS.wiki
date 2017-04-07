# 3-way

      three_way_model <- svm(stance ~ ., data = fine_annotated_binary_features[, c(3, 16:39)], kernel = "radial", gamma = 0.5, cost = 2)

      three_way_model_SV <- fine_annotated_binary_features[three_way_model$index,]

      three_way_SV_model <- svm(stance ~. , data = three_way_model_SV[, c(3, 16:39)], gamma = 0.5, cost = 0.5)

# two-way-stance-vs-none

      two_way_stance_vs_none_model <- svm(stance ~ ., data = binary_stance_vs_none[, c(3, 16:39)], kernel = "radial", gamma = "0.5", cost = 0.5)

      two_way_stance_vs_none_model_SV <- binary_stance_vs_none[two_way_stance_vs_none_model$index, ]

      two_way_stance_vs_none_SV_model <- svm(stance ~ ., data = two_way_stance_vs_none_model_SV[, c(3, 16:39)], kernel = "radial", gamma = 0.5, cost = 0.5)

# two-way-strong-vs-weak 

      two_way_strong_vs_weak_model <- svm(stance ~. , data=binary_strong_vs_weak[, c(3, 16:39)], kernel = "radial", gamma = 0.5, cost = 2)

      two_way_strong_vs_weak_model_SV <- binary_strong_vs_weak[two_way_strong_vs_weak_model$index, ]

      two_way_strong_vs_weak_SV_model <- svm(stance ~., data = two_way_strong_vs_weak_model_SV[, c(3, 16:39)], kernel = "radial", gamma = 0.5, cost = 0.5)
