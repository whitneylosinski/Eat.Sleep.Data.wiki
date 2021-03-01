![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

Note:  this page is under development as we progress with the model.

## Machine Learning Model Development

Click the following link to go to the preliminary exploratory linearRegressor model:

![MLR model ](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/mlr_model/mlr_model.ipynb)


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

3.  Dropped the following variables for the first pass:

*  Long
*  Lat
*  Price - used price from CY dataset rather than full listings
*  host since
*  date scraped
   *  These two are combined into the variable days hosting by taking the difference between them.

4.  Merge the 3 data files

*   After merging by ID, dropped ID since it is a unique identifier

5.   Use label Encoder on the object variables except the binary ones

*  Merge the new Label Encoded variables into the merged dataset and drop the original named variables
*  Neighborhood is 1 - 35 but this is not numerically related to the price - these are randomly named. 

6. The data is divided between X and y to get ready for the MLM training
*  X = merged file less the target variable "price"
*  y = target variable "price"

7.  The data is now split between test and Training data sets using the default 75/25 split.  
*  Ran the model with the "stratify" option in train test and split which results in this error:
ValueError: The least populated class in y has only 1 member, which is too few. The minimum number of groups for any class cannot be less than 2.
*  Removed the stratify option for baseline

8.  Scaled the X_test and X_train because some of the variables have large values and many are just 1,0

Now Scaled


RANDOM FOREST MODEL

Since the linear regressor did not produce satisfactory results, we created a Random Forest Regressor Model.  This takes in all the same data sets and does the same cleaning/merge procedures as above except we now use OneHotEncoder on all objects except dropping the binary.  This gives 35 columns for Neighborhood. This is reasonable since the numbering of the neighborhoods is random so the 1-18 is not representative of the relative value of the neighborhood.   

The selection of the test/train split is preliminarily set to the default 25/75.  In addition, the number of estimators has been randomly set to 100.  We also have not limited the depth of the calculation.   

We look at many metrics to evaluate the model including R2, adjusted R2, MSE and MAE.  These all come in at very high levels.  This may be due to over-fitting of the model which we are now working on.

We have used the permutatino method of calculating the feature importance.  We have noted that this matrix Changes when we re-run the model.  So again we will be investigating what is going on here.  


