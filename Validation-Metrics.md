## Selecting the best metrics for evaluating a model
This is a multi output regression prblem, thus we can only train/evaluate our models using **regression** losses/metrics.

With _tf.keras_ we have the option of using the following built in losses/metrics:
⋅⋅* Accuracy
⋅⋅* RootMeanSquaredError
⋅⋅* MeanAbsoluteError
⋅⋅* MeanAbsolutePercentageError
⋅⋅* MeanSquaredError
..* MeanSquaredLogarithmicError
⋅⋅* CategoricalHinge
⋅⋅* CosineSimilarity
⋅⋅* KLDivergence
⋅⋅* LogCoshError

A possible strategy for selecting a set of metrics which can objectively measure a model's performance could be as follows:
⋅⋅* Plot training and validation error curves of the default DNN model in tensorboard **_for all of the above metrics_**
..* Select a subset of metrics which are not being minimized to a sufficient degree (relative to others). The idea is to correspond the poor performance of the model with the relevant metric values. Metrics which are already converging to a very low value are not useful and can be discarded. 


Using the above strategy, we have candidate 5 metrics as follows: `RootMeanSquaredError`, `MeanAbsoluteError`, `MeanAbsolutePercentageError`, `MeanSquaredError` and `CategoricalHinge`.

We can now set any one of these 5 metrics as our loss function whilst also tracking the values of the other four in tensorboard. _Model A_ will be objectively better than _Model B_ if _Model A_ manages to minimize a majority of these metrics better than _Model B_. 

Here's an example of the plots we obtain when setting each of these metrics (excluding MAPE and categorical hinge) as our loss function, one by one:

Training default DNN with RMSE as loss function:

![alt text](images/rmse_vs_all.png "Minimizing RMSE")


Training default DNN with MAE as loss function:

![alt text](images/mae_vs_all "Minimizing MAE")


Training default DNN with MSE as loss function:

![alt text](images/mse_vs_all.png "Minimizing MSE")









