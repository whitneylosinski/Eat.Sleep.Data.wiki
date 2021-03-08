![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

Note:  this page is under development as we progress with the model.

## Machine Learning Model Development

We tested two types of models; Multiple Linear Regression and Random Forest Regressor.  
The Pre-Processing of data was similar on both although we used a standard scaler on the Linear Regression which is not necessary for a Random Forest.  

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

6.  For the Random Forest, we used OneHotEncoding to convert the Neighbourhood_cleansed into separate features.
 
7.  Used pd.get_dummies to encode the "month" variable


### Multiple Linear Regression:

To view the the preliminary exploratory linearRegressor model notebook, click the following link:

- <a href = "https://github.com/whitneylosinski/Eat.Sleep.Data/blob/mlr_model/mlr_model.ipynb"> MLR model </a>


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


6. The data is divided between X and y to get ready for the MLM training
*  X = merged file less the target variable "price"
*  y = target variable "price"

7.  The data is now split between test and Training data sets using the default 75/25 split.  

*  Ran the model with the "stratify" option in train test and split which results in this error:
ValueError: The least populated class in y has only 1 member, which is too few. The minimum number of groups for any class cannot be less than 2.
*  Removed the stratify option for baseline

8.  Scaled the X_test and X_train because some of the variables have large values and many are just 1,0

Now Scaled


### RANDOM FOREST MODEL

To view the the preliminary Random forest Regressor model notebook, click the following link:
- <a href = "https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/1_RFR_Baseline_test.ipynb"> MLR model before feature selection</a>

Since the linear regressor did not produce satisfactory results, next we created a Random Forest Regressor Model.  This model was tested on the same datasets and used the same cleaning/merge procedures as the above MLR model except, in this case, we used OneHotEncoder (as opposed to LabelEnconder used prior) on all objects except dropping the binary.  This resulted in 35 columns for "Neighborhood". This is reasonable since the numbering of the neighborhoods is random so the 1-18 is not representative of the relative value of the neighborhood.   

For the train_test_split method, we kept the default 75/25 split.  In addition, the number of estimators were set arbitrarily to 100.  We also did not limit the max_depth in the model and found that the model was able to handle all calculations well without governance.  

To evaluate the model, a variety of metrics were employed.  These including the R-squared, adjusted R-Squared, Mean Squared Error and Mean Absolute Error.  These all produced very high levels.  As a result, we are addressing any potential concerns that our model's high success may be due to over-fitting to the dataset.

Following this preliminary "baseline" test prior to feature reduction, we continued testing the model repeatedly with the same parameters as mentioned prior each time we performed a successive feature selection step.  For instance, we used a collinearity matrix to determine which features were being over-weighted and, thus, bucketed some of these columns and retested the random forest regressor.  We also used a permutation variant of a random forest feature importance listing method to determine which features were the highest contributors to successful prediction in our model and, likewise, retested our random forest regressor again after reducing features accordingly.  At this stage, however, we have discovered some oddities in our remaining features that appear to behave inconsistently when we re-run our model.  As such, we are currently investigating how to address these challenges by re-examining outliers and other unexpected traits in the dataset.

To view the most recent Random Forest Regressor Model notebook after feature selection, click the following link:
- <a href = "https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/3_permutation_and_final_RFR_test.ipynb">RF Regressor Model after feature selection</a>

The following graph illustrates the metrics resulting from our baseline and current models.  The difference between them is further exploration of the data after discovering the over fitting of the RF model.  

![Baseline Metrics](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/Metrics_baseline.PNG)

![After Adjustments Metrics](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/Metrics_after.PNG)


