Name Karabo Ramukakate
Student number 230501419
Github repository link https://github.com/Senior-Ramz/practical-test.git


Question 1 
1.1	Explain why supervised learning requires labelled examples of books.

Supervised learning learns a mapping from inputs labels by minimizing an error between predictions and known targets. Labels provide the correct output for each training example so the model can compute errors and update parameters Without labelled examples there is no training signal to guide learning . the model cannot tell which predictions are correct or incorrect.

1.2	Describe why clustering is considered an unsupervised learning method. 

Clustering algorithms (e.g., KMeans used in the notebook) group items by similarity in feature space without seeing any ground-truth labels. The algorithm uses only feature structure (distances, centroids) to partition data into clusters. Since no labelled targets are provided, clustering discovers patterns/structure automatically 

1.3	In what way does reinforcement learning improve upon simple trial-and-error? (4 marks)

Reinforcement learning (RL) augments trial-and-error with two key elements:  a reward signal that evaluates actions and a policy that is gradually improved using past experience. RL uses credit assignment and value estimation (e.g., Q-values, policy gradients) so the agent learns which sequences of actions lead to long-term reward rather than purely random trialing. It can exploit temporal structure (delayed rewards), balance exploration/exploitation systematically, and generalize policies across similar states . improving efficiency and performance over naïve random trial-and-error.

Question 2

 2.1: Interpret the meaning of a prediction value of −1 for the book with features (3, 2)
In the context of this Perceptron implementation, the prediction value of -1 indicates that the book with features (3, 2) is classified into the negative class. Given the target values are 1 and -1, a prediction of -1 suggests the model has classified this particular input as belonging to the class represented by -1.

 2.2 total number of misclassifications observed across 10 epochs
  Errors per epoch: [2, 1, 2, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,       0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
Total errors across 10 epochs: 8

 2.3 Explain why the error rate reaches zero by the seventh epoch

The error rate reaches zero by the seventh epoch because the Perceptron algorithm has converged to a solution that correctly classifies all the training examples by that point. This happens when the weights (self.w_) are adjusted in such a way that the decision boundary correctly separates the classes represented by 1 and -1 in the given dataset. The Perceptron's learning rule updates weights based on misclassifications, and once it correctly classifies all samples, no further updates are needed, leading to zero errors.

Question 3
3.1 Which classifier provided a clearer separation of the two classes, and why?
In this case, since we're comparing Logistic Regression and SVM (with a linear kernel) on the Iris dataset for Setosa vs. Versicolor, SVM is likely to provide a clearer separation because it focuses on maximizing the margin between the classes. SVM aims to find the hyperplane that maximally separates the classes, which can lead to a clearer separation compared to Logistic Regression when the data is linearly separable.

3.2 Explain the advantage of SVM with kernel functions compared to Logistic Regression.
SVM with kernel functions has a significant advantage over Logistic Regression when dealing with non-linearly separable data. By using kernel functions (like polynomial, radial basis function (RBF), etc.), SVM can transform the data into a higher-dimensional space where it becomes linearly separable, allowing for more complex decision boundaries. Logistic Regression, in its basic form, is limited to linear decision boundaries unless you manually add polynomial features or use regularization techniques to handle non-linearity. SVM's kernel trick enables it to handle non-linear relationships efficiently without explicitly transforming the data into higher dimensions.

Question 4
4.1 Discuss the importance of feature scaling in model training.
Feature scaling is crucial in model training because many machine learning algorithms are sensitive to the scale of the features. For example, algorithms like distance-based methods (k-NN, SVM with RBF kernel) or gradient descent-based methods perform better when features are on a similar scale. Scaling helps to:
-	Prevent features with large ranges from dominating the model.
-	Improve convergence speed of gradient descent.
-	Make model coefficients more interpretable in some cases.

4.2 What could go wrong if categorical variables remain unencoded before model fitting?
-	Models might not handle them correctly: Many machine learning models can't handle categorical data directly and might throw errors or produce unexpected results.
-	Incorrect distance calculations: In algorithms like KNN or clustering, treating categorical as numerical can lead to nonsensical distance calculations.
-	Poor model performance or crashes: Some models like linear regression might interpret categorical as numerical, leading to incorrect coefficients or crashes.
-	Loss of categorical meaning: Without encoding, the model might not capture the categorical nature of the data properly.
-	Inconsistent results: Depending on how the model interprets the categorical data, results might be inconsistent or hard to interpret
Question 5
5.1  the first 2 principal component captured 97.77 of  the variance in the iris dataset

5.2 PCA (Principal Component Analysis) is an effective technique for visualizing high-dimensional data because it helps to reduce the dimensionality of the data while retaining most of the information. Here's why:

-	Dimensionality reduction: PCA transforms high-dimensional data into lower dimensions (like 2D or 3D) making it possible to visualize data that would otherwise be hard to plot or understand.
-	Captures variance: PCA focuses on capturing the directions (principal components) where the data varies the most. This means the reduced data retains the most important patterns and structures.
-	Simplifies interpretation: By reducing dimensions to 2 or 3, you can plot the data and spot clusters, outliers, or patterns visually, which is  super helpful for understanding complex data.

Question 6

6.1 Why does cross-validation provide a more reliable performance estimate than a single train/test split? 
 Cross-validation (e.g., k-fold CV) repeatedly splits data into different train/validation folds and averages performance across folds. This reduces variance from a single arbitrary split, tests the model on multiple unseen subsets, and gives a more robust estimate of generalization. It also helps reveal if performance is dependent on particular subsets (overfitting to one split) and yields a more stable estimate of hyperparameter performance.

6.2 How does hyperparameter tuning help prevent overfitting? 
Hyperparameters (e.g., regularization strength C for Logistic Regression) control model complexity and learning behaviour. Tuning via cross-validated search chooses hyperparameters that achieve the best validation performance rather than training performance. For example, stronger regularization (smaller C) reduces weight magnitudes and model variance, preventing the model from fitting noise. Cross-validated tuning picks hyperparameters that generalize best across folds, thereby reducing overfitting to the training set.

Question 7
7.1 Explain why ensemble models often outperform individual models.
Ensemble models often outperform individual models because they combine the predictions of multiple models to improve overall performance. This can lead to:
-	Reduced overfitting: By averaging or voting across models, ensembles reduce the impact of any single model's errors.
-	Increased robustness: Ensembles can handle different aspects of the data better due to the diversity of models.
-	Improved accuracy: Combining models often leads to better predictions than any single model.

7.2 Based on results, which method performed better — Bagging or Boosting — and why?
Which method performed better — Bagging or Boosting — and why? (5 marks)
On a quick train/test split of the Wine dataset (30% test, random_state=1):
- Random Forest accuracy = 1.0000
- AdaBoost accuracy = 0.9815
Interpretation: whichever accuracy is higher performed better on this split. Random Forest (bagging) reduces variance and handles noisy features; AdaBoost (boosting) focuses on correcting difficult examples and can reduce bias but is more sensitive to noise and outliers. Conclusion should be based on cross-validated results, but the numbers above give a quick indication for this dataset and split.
Question 8:

8.1 What sentiment prediction is likely made for the sentence: "The book was good"?
Given the training data ("I loved the book" → positive, "Terrible story" → negative, "Amazing characters" → positive) and the sentence "The book was good", the sentiment prediction is likely positive because "good" has a positive connotation similar to "loved" and "amazing".

8.2 Explain why text preprocessing (such as tokenization and stopword removal) is crucial for classification accuracy.
-	Reduces noise: Stopwords (like "the", "was") don't add much meaning to the sentiment or classification task.
-	Focuses on key features: Tokenization breaks text into meaningful units for analysis.
-	Improves efficiency: Removing unnecessary words speeds up processing and can improve model performance.
-	Helps with dimensionality reduction: Preprocessing reduces the feature space by removing less informative words.
-	Enhances model generalization: By focusing on important words, models can generalize better to unseen data.

Question 9
9.1 Which model achieved a lower RMSE, and why? (5 marks)
On the dataset used in this environment (california housing if available),
- Linear Regression RMSE = 0.5179
- Random Forest Regressor RMSE = 23.7954

Interpretation: the model with the lower RMSE performed better at fitting the target. Random Forest often achieves lower RMSE on complex datasets because it models non-linear relationships and interactions; Linear Regression assumes linear relationships and can underfit when the true function is non-linear.

9.2 Explain why a Random Forest Regressor can outperform Linear Regression in certain datasets. 
Random Forests are ensembles of decision trees that capture nonlinearities and feature interactions automatically. They are robust to outliers and irrelevant features, reduce variance via bagging (averaging many trees), and do not require feature scaling or a linear relationship. Thus on datasets with nonlinear patterns, heteroskedasticity, or complex interactions, Random Forests often achieve lower prediction error than Linear Regression, which cannot capture nonlinearity without engineered features.


Question 10
10.1 KMeans commonly recovers clusters that align well with Iris-setosa (it’s well separated) but has more mixing between Iris-versicolor and Iris-virginica because those species overlap in feature space. So cluster purity is highest for setosa and lower for the other two. Thus clusters partially align with true species but not perfectly. That demonstrates that unsupervised clusters capture structure but may not correspond exactly to human labels when classes overlap.

10.2 Clustering is categorized as an unsupervised learning method because it works without labelled data.
In clustering, the algorithm is not told what the correct groups or categories are. it only receives the input features (e.g., characteristics of books or flowers) and must discover natural patterns or groupings based on similarity or distance between data points.
In context of the “Robot Librarian” analogy:
The robot librarian doesn’t know the genres (labels) of books. It simply groups books by patterns it detects like topic similarity or writing style without anyone telling it what each group represents.

