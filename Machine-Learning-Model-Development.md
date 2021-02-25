Note:  this page is under development as we progress with the model.

## Machine Learning Model Development

Click the following link to go to the preliminary exploratory linearRegressor model:

![MLR model ](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/mlr_model/mlr_model.ipynb)


We chose to start with a multiple linear regression model because we have a continuous target variable. We also want to run it on all of the features in the dataset so we can explore all features before making eliminations or adjustments.  Since our target variable is "Price" which is continuous, we have selected to look at models that can predict continuous variables.  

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


2.  Connect to Postgres database hosted on heroku

Note that Heroku rotates credentials periodically and updates applications where the database is attached so the credentials can change. 


3.  Dropped the following variables for first pass:

*  Long
* Lat
* Price - used price from CY dataset rather than full listings
* host since
* date scraped
*   These two are combined into the variable days hosting by taking the difference between them.

After merging by ID, dropped ID since it is a unique identifier

Used label Encoder to transform variables

target y = price
x = all features except price

Dropped price
Now Scaled

Ran the model with the "stratify" option in train test and split which results in this error:

ValueError: The least populated class in y has only 1 member, which is too few. The minimum number of groups for any class cannot be less than 2.

This means that the Villa row is probably causing problems since it has a lot of variables that no other ones have so we need to drop this row. 

Noted that several categorical variables such as neighborhood should be OneHotEncoded rather than label encoded.  Added the OneHotEncoding on all objects except dropping the binary.  This gives 35 columns for Neighborhood.  

Added various evaluation metrics.  All produced very high correlations and scores.  
