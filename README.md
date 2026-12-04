Day 09 – Machine Learning: Overfitting, Underfitting & Regularization
My Learning Journey

On Day 9 of my Machine Learning journey, I focused on understanding why a model can perform well on its training data but struggle with new, unseen examples. After learning model evaluation on Day 8, I explored how model complexity affects performance and how regularization can help reduce overfitting.
Topics I Covered
1. Overfitting
Overfitting happens when a model fits the training data too closely, including noise or patterns that do not generalize. A common warning sign is very high training performance with noticeably lower test performance.
2. Underfitting
Underfitting happens when a model is too simple to capture useful patterns. It usually performs poorly on both training and test data.
3. Good Fit and Generalization
I explored how to balance model complexity so that a model learns meaningful patterns and performs well on data it has not seen before.
4. Regularization
I studied regularization as a way to discourage overly complex models.
- L1 (Lasso): penalizes the absolute values of coefficients and can set some coefficients to zero.
- L2 (Ridge): penalizes squared coefficient values and generally shrinks coefficients toward zero.
- In scikit-learn Logistic Regression, a smaller C means stronger regularization.
5. Decision Tree Complexity
I experimented with different max_depth values in a Decision Tree and compared training accuracy with test accuracy. This showed how a shallow tree may underfit and a very deep tree may overfit.
Practical Work I Completed
In the Google Colab notebook, I:
1. Loaded the Iris dataset from scikit-learn.
2. Split the data into training and testing sets.
3. Trained Decision Tree models with different maximum depths.
4. Compared training and test accuracy.
5. Visualized the results.
6. Compared L1 and L2 regularized Logistic Regression models.
7. Reflected on which models generalized better.
Challenges I Faced
Some concepts took extra attention:
- Understanding why high training accuracy does not guarantee high test accuracy.
- Distinguishing overfitting from underfitting using training and test scores.
- Understanding how changing Decision Tree depth affects model complexity.
- Learning the difference between L1 and L2 regularization.
- Remembering that the best model is not necessarily the one with the highest training accuracy.
These exercises helped me connect the theory to actual model behaviour.
What I Learned
My main takeaway is that a machine learning model should not simply memorize its training examples. It should learn patterns that also work on unseen data. I also learned that regularization and controlling model complexity can help improve generalization.

For reliable model selection, a validation set or cross-validation should be used; the test set should be kept for final evaluation.
Tools and Technologies
- Python
- Google Colab
- Scikit-learn
- Pandas
- Matplotlib
