**DecisionTreeClassifier**(criterion=’gini’, splitter=’best’, max_depth=None, min_samples_split=2, min_samples_leaf=1, min_weight_fraction_leaf=0.0, max_features=None, random_state=None, max_leaf_nodes=None, min_impurity_decrease=0.0, min_impurity_split=None, class_weight=None, presort=False)

### **parameters:**
**splitter** : string, optional (default=”best”)
The strategy used to choose the split at each node. Supported strategies are “best” to choose the best split and “random” to choose the best random split.

**max_depth** : int or None, optional (default=None)
The maximum depth of the tree. If None, then nodes are expanded until all leaves are pure or until all leaves contain less than min_samples_split samples.

### **freqently used Methods:**
**fit**(self, X, y[, sample_weight, …])	Build a decision tree classifier from the training set (X, y).

**get_params**(self[, deep]) Get parameters for this estimator.

**predict**(self, X[, check_input]) Predict class or regression value for X.

Returns:
  y : array of shape = [n_samples] or [n_samples, n_outputs]. The predicted classes, or the predict values.

**predict_proba**(self, X[, check_input]) Predict class probabilities of the input samples X.

**score**(self, X, y[, sample_weight])	Returns the mean accuracy on the given test data and labels.
