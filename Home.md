# XGBoost Parameter Tuning
## Parameters
1. Booster Parameters
    1. eta (learning_rate)
    2. min_child_weight (the minimum sum of weights of all observations required in a child)
    3. max_depth/max_leaf_nodes
    4. colsample_bytree (the fraction of columns to be randomly samples for each tree, typical 0.5 ~ 1)
    5. gamma (minimum reduction in loss function required to make a split)
    6. lambda (L2 regularization term on weights)
    7. subsample (typical ~0.8 but can be fine-tuned further)
2. Learning Task Parameters
    1. objective (reg:linear; binary:logistic; multi:softmax; multi:softprob;)
    2. eval_metric (error, auc, rmse, mae, logloss, merror, mlogloss)
    3. seed (the random number seed)
    4. number_boosting_rounds
## General Approach for Parameter Tuning
1. Choose a relatively high learning rate (0.1 by default, 0.05 ~ 0.2 should work)
2. Determine the optimum number of trees for this learning rate (40 ~ 70)
3. Tune tree-specific parameters
4. Tune regularization parameters
5. Lower the learning rate and increase the estimators proportionally to get more robust models. 
#### Fix learning rate and number of estimators for tuning tree-based parameters
1. Set initial values for the following parameters:
    1. max_depth = 5 : This should be between 3-10. I’ve started with 5 but you can choose a different number as well. 4-6 can be good starting points.
    2. min_child_weight = 1 : A smaller value is chosen because it is a highly imbalanced class problem and leaf nodes can have smaller size groups.
    3. gamma = 0 : A smaller value like 0.1-0.2 can also be chosen for starting. This will anyways be tuned later.
    4. subsample, colsample_bytree = 0.8 : This is a commonly used used start value. Typical values range between 0.5-0.9.
    5. scale_pos_weight = 1: Because of high class imbalance.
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