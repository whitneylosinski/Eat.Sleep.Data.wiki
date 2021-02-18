## Machine Learning Model Development

We chose to start with a multiple linear regression model to be run on all of the features in the dataset.  Since our target variable is "Price" which is continuous, we have selected to look at models that can predict continuous variables.  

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