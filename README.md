Project Summary: Advanced Time Series Forecasting Using Prophet and Meta-Learning
Objective

The project aims to develop an advanced time series forecasting pipeline that intelligently predicts the hyperparameters of Prophet for new time series segments using meta-learning. The primary goal is to enhance forecasting accuracy by automating the selection of optimal model hyperparameters based on the characteristics of the input time series, rather than relying on default values or manual tuning.

The pipeline integrates three major components:

Prophet: A widely used, flexible forecasting model capable of handling trend, seasonality, and holidays.

Meta-Learning (XGBoost): Learns patterns between time series characteristics and optimal Prophet hyperparameters.

Evaluation and Visualization: Measures performance improvements and compares forecasts from meta-learned parameters versus baseline parameters.

Pipeline Overview

The pipeline is structured to process time series data end-to-end, starting from feature extraction to model evaluation and visualization:

Environment Setup:

The project creates structured directories for models and outputs.

Ensures all dependencies like Prophet, XGBoost, scikit-learn, pandas, NumPy, and Matplotlib are installed and compatible with each other.

Special attention is given to resolving Prophet and PyStan version conflicts, which are common in modern Python environments.

Feature Engineering (Meta-Features):

Each time series segment is analyzed to extract meta-features that summarize its behavior and structure.

Features include:

Length of series: Number of observations.

Statistical measures: Mean and standard deviation.

Trend indicators: Linear slope to measure general trend direction.

Autocorrelation: Short-term and seasonal lag autocorrelations to capture repeating patterns.

Spectral entropy: Quantifies the complexity or randomness of the series.

Seasonality strength: Measures daily or weekly seasonality intensity.

These meta-features act as inputs to the meta-learner, allowing it to map series characteristics to optimal model settings.

Meta-Learner Model (XGBoost):

Two types of targets are predicted:

Continuous hyperparameters:

changepoint_prior_scale, seasonality_prior_scale, changepoint_range

Categorical hyperparameter:

seasonality_mode (additive or multiplicative)

A multi-output regressor predicts the continuous hyperparameters simultaneously.

A separate classifier predicts the seasonality mode.

Both models are trained using historical time series data with known optimal Prophet parameters.

Preprocessing ensures features are scaled appropriately.

Predicting Hyperparameters for New Series:

For any new time series segment, the meta-features are extracted.

The trained meta-learner predicts a set of hyperparameters tailored to that segment.

These predicted hyperparameters are then fed into Prophet to generate forecasts.

Forecasting with Prophet:

Two models are fit for comparison:

Meta-Learner Prophet: Uses predicted hyperparameters.

Baseline Prophet: Uses default Prophet parameters.

A typical segment is split into training (first 85%) and validation (last 15%) to evaluate forecast accuracy.

Forecasts are generated for the validation period and compared against actual values.

Evaluation Metrics:

Root Mean Squared Error (RMSE): Measures overall deviation of forecasts from true values.

Mean Absolute Scaled Error (MASE): Evaluates forecast accuracy relative to a naive forecast.

Results are saved in a JSON file, along with the predicted hyperparameters for reproducibility.

Visualization:

Forecasts from meta-learner and baseline models are plotted alongside the true values.

This allows a clear visual comparison of performance.

The figure is saved for reporting purposes.

Special care is taken to combine training and validation series correctly, avoiding deprecated methods like Series.append() by using pd.concat().

Key Challenges and Solutions

Prophet and PyStan Compatibility:

Older versions of Prophet relied on fbprophet and older PyStan, leading to stan_backend errors.

Solution: Install the latest compatible prophet and pystan versions and ensure kernel/runtime restarts to load them.

Meta-Feature Consistency:

Some features might be missing for certain series (e.g., weekly autocorrelation for short series).

Solution: Adjust feature extraction to handle missing features and align training and test sets.

Pandas Updates:

Series.append() is deprecated in modern pandas.

Solution: Use pd.concat() to combine series for plotting and processing.

Evaluation and Reproducibility:

Storing predicted parameters, metrics, and plots ensures results are reproducible and interpretable.

Benefits of the Meta-Learning Approach

Adaptive Forecasting: Meta-learner automatically recommends Prophet hyperparameters for new time series, reducing manual tuning.

Improved Accuracy: Using predicted parameters often yields lower RMSE and MASE than baseline default parameters.

Generalization: Works across multiple types of time series with different lengths, trends, and seasonal patterns.

Automation: Entire pipeline from feature extraction to evaluation can run in a Jupyter notebook or Colab environment.

Future Extensions

Bayesian Hyperparameter Optimization:
Integrate Optuna for further fine-tuning of predicted hyperparameters in a data-driven way.

Multi-Seasonality Support:
Handle complex seasonal patterns (e.g., hourly + weekly + yearly).

Batch Processing:
Apply the pipeline to multiple time series simultaneously, making it suitable for enterprise forecasting scenarios.

Uncertainty Visualization:
Include prediction intervals in plots to quantify forecast confidence.

Conclusion

This project demonstrates a robust, intelligent time series forecasting framework. By combining Prophet’s flexibility with a meta-learning approach:

The system learns from historical time series to predict optimal hyperparameters.

Forecasting accuracy is improved over default parameters, especially for series with unusual trends or seasonalities.

The pipeline is reproducible, modular, and extendable, making it suitable for both research and production use in real-world forecasting tasks.
