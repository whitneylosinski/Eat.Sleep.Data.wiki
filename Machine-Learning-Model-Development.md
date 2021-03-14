![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

Note:  this page is under development as we progress with the model.

## Machine Learning Model Development

In the first round of tests, we experimented with several machine learning models.  The greatest amount of focus was expended to test Multiple Linear Regression and Random Forest Regressor.  Furthermore, we tested Ridge Regression, Lasso Regression, and Partial Least Squares regression but they all performed similarly to the Linear Regression so we did not pursue those beyond the scope of the linear regression test.  We also tested XGBoost and Neural networks and found those likewise did not improve performance over the Random Forest.  So our additional work was concentrated on the Random Forest in the initial testing stage.

The Pre-Processing of data was similar on all although we used a standard scaler on the Linear Regression which is not necessary for a Random Forest.  

### Pre-processing the data within the MLM

1.  Dropped the following variables for the first pass:

*  longitude - overlap with neighborhood
*  latitude - overlap with neighborhood
*  price - used price from CY dataset rather than full listings
*  host_since - this date was used to calculate days_hosting
*  last_scraped- this date was used to calculate days_hosting
   *  These two are combined into the variable days_hosting by taking the difference between them.

2.  Merge the 3 data files

*   After merging by ID, dropped ID since it is a unique identifier

3.   Use label Encoder on all object variables except the binary ones

4.  Merge the new Label Encoded variables into the merged dataset and drop the original named variables

5.  For the Baseline Linear Regression, after splitting into test/train, each portion is separately scaled using StandardScaler

6.  For the Random Forest, we used OneHotEncoding to convert the objects into separate features not including binary.
 
7.  Used pd.get_dummies to encode the "month" variable


###  Description of how data was split into training and testing sets

The data is split between test and Training data sets using the default 75/25 split. We have used a constant random state of 78 through each model.   

*  We ran the model with the "stratify" option in train test and split which results in this error:
ValueError: The least populated class in y has only 1 member, which is too few. The minimum number of groups for any class cannot be less than 2.

*  Removed the stratify option because we have some unique instances that cannot be split between the train and test.  These should fall out in the feature elimination process.  


### Multiple Linear Regression:

To view the the preliminary exploratory linearRegressor model notebook, click the following link:

- <a href = "https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/Machine_Learning_Notebooks/000_Baseline_Linear_Regression.ipynb"> MLR model </a>


Since our target variable is "Price" which is continuous, we have selected to look at models that can predict continuous variables.  As such, we first chose to try a multiple linear regression model.  Following below are the steps included in the implementation of this first model:

1.  Dependencies:

*  pandas
*  numpy
*  sqlalchemy create_engine
*  psycopg2 - this needs to be installed to connect to Postgres database
  ```
 # go to anaconda python data prompt and run 
  conda deactivate
  conda install psycopg2
```
*  time
*  path from pathlib
*  matplotlib
*  sklearn.linear_model - LinearRegression
*  sklearn - LabelEncoder
*  sklearn - StandardScaler


2.  Connect to Postgres database hosted on Heroku

*  Imports the three cleaned databases that have a key value of "id"
*  Credentials to access the database are included in the code

Note that Heroku rotates credentials periodically and updates applications where the database is attached so the credentials can change. 


3. After pre-processing, the data is divided between X and y to get ready for the MLM training

*  X = merged file less the target variable "price"
*  y = target variable "price"

7.  The data is now split between test and Training data sets using the default 75/25 split.  

8.  For the Linear Regression, we scaled the X_test and X_train data sets because some of the variables have large values and many are just 1.

9.  the result of initial model is R2 = .57 on training set and .59 on test set.  The adjusted R2 is .50 for test set and .55 for the training set.  




### RANDOM FOREST MODEL

To view the the preliminary Random forest Regressor model notebook, click the following link:
- <a href = "https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/1_RFR_Baseline_test.ipynb"> MLR model before feature selection</a>

Since the linear regressor did not produce satisfactory results, we followed this venture by creating a Random Forest Regressor Model.  This model was tested on the same datasets and used the same cleaning/merge procedures as the above MLR model except, in this case, we used OneHotEncoder (as opposed to LabelEnconder) on all objects except dropping the binary.  This resulted in 35 columns for "Neighborhood". This is reasonable since the numbering of the neighborhoods is random so the 1-18 is not representative of the relative value of the neighborhood.   

For the train_test_split method, we kept the default 75/25 split.  In addition, the number of estimators for the Random Forest was set arbitrarily to 100.  We also did not limit the max_depth in the model and found that the model was able to handle all calculations well without governance.  However, running a test model using a limited number of leaves increased the R2 significantly.  This is being explored for the final model.  

To evaluate the model, a variety of metrics were employed.  These include the R-squared, adjusted R-Squared, Mean Squared Error and Mean Absolute Error.  These all produced very meaningful indications.  However, there is concern that these are falsely too good and as a result, we are addressing any potential concerns that our model's high success may be due to over-fitting to the dataset.

Following preliminary "baseline" testing prior to feature reduction, we explored possible over-fitting indications.  First, we used a collinearity matrix to determine which features were being over-weighted.  The result of this was that we bucketed some of these columns and retested the RF model.  We also did some more deep exploration into the data and found that there may be a problem with the way the CY seasonality data is being treated by the RF algorithm.  At this stage, however, we have discovered additional oddities in our remaining features that appear to behave inconsistently when we re-run our model.  As such, we are currently investigating how to address these challenges by re-examining outliers and other unexpected traits in the dataset.

For feature selection, we have used a permutation variant of a random forest feature importance listing method to determine which features are the highest contributors to successful prediction in our model and, likewise, retested our random forest regressor again after reducing features accordingly.  None of the feature reduction techniques contributed significantly to improve the metrics from our model.  

To view this version of the Random Forest Regressor Model notebook after feature selection, click the following link:
- <a href = "https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/3_permutation_and_final_RFR_test.ipynb">RF Regressor Model after feature selection</a>

The following graph illustrates the metrics resulting from our baseline tests as well as the tests after feature reduction.  The difference between them is further exploration of the data after discovering the over fitting of the RF model.  

![Baseline Metrics](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/Metrics_baseline.PNG)

![After Adjustments Metrics](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/Metrics_after.PNG)


## Note, this concludes the initial "draft" testing exploration process which included the calendar data.  To learn about the additional testing procedures which occurred after dropping the calendar data and lead to the final Random Forest Regressor model, refer back to the homepage Readme under the heading "Second Round Machine Learning Model Tests" and follow to the end.

