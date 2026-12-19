# Iris Flower Species Classification: Results

## Dataset Overview

The Iris flower dataset from MIT OpenCourseWare was used for this classification task.

The dataset contained 150 observations across five columns: four numerical features and one target variable, `Species`.

The class distribution was:

| Species    | Number of Observations | Percentage |
| ---------- | ---------------------- | ---------- |
| Setosa     | 50                     | 33.33%     |
| Versicolor | 50                     | 33.33%     |
| Virginica  | 50                     | 33.33%     |
| **Total**  | **150**                | **100%**   |

The dataset was divided into training and testing sets using an 80:20 split, with stratification to preserve the class distribution.

The numerical features were standardized using StandardScaler. The scaler was fitted on the training data and then used to transform both datasets.

## Exploratory Data Analysis

Exploratory Data Analysis was performed to understand the distributions and relationships between the four numerical features.

### Key Observations

- Setosa showed a distinct distribution compared to Versicolor and Virginica.
- Versicolor and Virginica showed some overlap across their feature distributions.
- Petal length and petal width had a strong positive correlation.
- The scatterplots provided an early indication of which species might be more difficult for KNN to distinguish.

![Iris_Correlations](iris_corr.png)
![Iris Pairplot](iris_pairplot.png)


## Model Performance Comparison

KNN classifiers were trained using different values of k, ranging from 3 to 19.

The following table compares their performance across five evaluation metrics.

| k  | Training Accuracy | Testing Accuracy | Precision | Recall  | F1-score |
| -- | ----------------- | ---------------- | --------- | ------- | -------- |
| 3  | 96.67%            | 90.00%           | 92.31%    | 90.00%  | 90.19%   |
| 5  | 96.67%            | 96.67%           | 96.97%    | 96.67%  | 96.66%   |
| 7  | 96.67%            | 93.33%           | 93.94%    | 93.33%  | 93.27%   |
| 9  | 96.67%            | 90.00%           | 90.48%    | 90.00%  | 89.97%   |
| 11 | 96.67%            | 90.00%           | 90.48%    | 90.00%  | 89.97%   |
| 13 | 96.67%            | 100.00%          | 100.00%   | 100.00% | 100.00%  |
| 15 | 96.67%            | 100.00%          | 100.00%   | 100.00% | 100.00%  |
| 17 | 94.17%            | 100.00%          | 100.00%   | 100.00% | 100.00%  |
| 19 | 93.33%            | 100.00%          | 100.00%   | 100.00% | 100.00%  |

Precision, recall, and F1-score were calculated using macro averaging.

### Key Observations

- Training accuracy remained constant at 96.67% from k = 3 through k = 15.
- Training accuracy declined to 94.17% at k = 17 and 93.33% at k = 19.
- Testing accuracy fluctuated across different values of k rather than increasing consistently.
- Testing accuracy reached 100% at k = 13 and remained there through k = 19.
- Increasing the number of neighbors did not necessarily improve training accuracy or guarantee better testing performance.

![Iris_LinePlot](train_test_compare.png)

## Confusion Matrix Analysis

Confusion matrices were examined to understand how classification errors changed with different values of k.

### Testing Results: k = 11 and k = 13

- At k = 11, three test observations were misclassified:
  - Two actual Virginica observations were predicted as Versicolor.
  - One actual Versicolor observation was predicted as Virginica.
- At k = 13, all 30 test observations were classified correctly, with no misclassifications.

This showed that the three classification errors observed at k = 11 were no longer present at k = 13, corresponding to the increase in testing accuracy from 90% to 100%.

### Training Results: k = 15, 17, and 19

| k | Total Errors | Virginica Predicted as Versicolor | Versicolor Predicted as Virginica |
| -: | -----------: | --------------------------------: | --------------------------------: |
| 15 | 4 | 3 | 1 |
| 17 | 7 | 5 | 2 |
| 19 | 8 | 6 | 2 |

### Observations

- All training misclassifications involved confusion between Versicolor and Virginica.
- Virginica was more frequently misclassified as Versicolor than the reverse.
- As k increased from 15 to 19, the number of training misclassifications increased from 4 to 8.
- Setosa remained correctly classified in all the confusion matrices examined.

These results were consistent with the overlap between Versicolor and Virginica observed during EDA. They also showed how increasing k changed the model's classification decisions on the training data.


## Final Conclusion

This project explored Iris flower species classification using K-Nearest Neighbors (KNN), focusing on how different values of k influence classification decisions and predictive performance.

The exploratory analysis provided an early indication of the model's classification behavior. Setosa was visually distinct from the other two species, while Versicolor and Virginica showed overlapping feature distributions.

The experiments demonstrated that increasing the number of neighbors did not guarantee better predictive performance. Testing accuracy fluctuated across different k values, reaching 100% at k = 13, 15, 17, and 19. However, training accuracy began declining after k = 15.

Overall, the project highlighted the importance of choosing an appropriate number of neighbors rather than simply increasing k. It also provided practical experience with exploratory data analysis, feature scaling, KNN classification, evaluation metrics, and confusion matrix analysis.
