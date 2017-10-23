# XGBoost Parameter Tuning
## Parameters
1. Tree-specific parameters
    1. min_samples_split
    2. min_samples_leaf/min_weight_fraction_leaf
    3. max_depth/max_leaf_nodes
    4. max_features (square root of total number of features, should check upto 30% ~ 40%)
2. Boosting parameters
    1. learning_rate
    2. n_estimators
    3. subsample (typical ~0.8 but can be fine-tuned further)
3. Miscellaneous parameters
    1. loss
    2. init
    3. random_state
    4. warm_start (?)
## General Approach for Parameter Tuning
Start by creating a baseline model. In this case, the evaluation metric is AUC so using any constant value will give 0.5 as result. Typically, a good baseline can be a GBM model with default parameters.
1. Choose a relatively high learning rate (0.1 by default, 0.05 ~ 0.2 should work)
2. Determine the optimum number of trees for this learning rate (40 ~ 70)
3. Tune tree-specific parameters
4. Lower the learning rate and increase the estimators proportionally to get more robust models. 
#### Fix learning rate and number of estimators for tuning tree-based parameters
1. Set initial values for the following parameters:
    1. min_samples_split : This should be ~0.5-1% of total values. If it's imbalanced class problem, it should take a small value from the range.
    2. min_samples_leaf : Can be selected based on intuition. 
    3. max_depth : Should be chosen (5-8)
    4. max_features = ‘sqrt’ : Its a general thumb-rule to start with square root.
    5. subsample = 0.8 : This is a commonly used used start value
2. Take the default learning rate of 0.1 and do a grid search for the optimum value of number of trees.   
    * if the best n_estimator turned out to be too high, try a higher learning rate; if it's too low, then try a smaller learning rate.
3. Tuning tree-specific parameters
The order of tuning variables should be decided carefully. You should take the variables with a higher impact on outcome first. For instance:   
step 1: max_depth and min_samples_split.   
step 2: min_samples_leaf
step 3: max_features
4. Tuning subsample and making models with lower learning rate
* try different subsample values. Lets take values 0.6,0.7,0.75,0.8,0.85,0.9.
* Now, we need to lower the learning rate and increase the number of estimators proportionally.