##  FEATURE SELECTION

After developing and running our initial model, it was clear that additional data cleaning would be needed.  

1.  Ran multi-collinearity matrix

![multicollinearity graph]()

Based on this analysis, we bucketed some amenity variables together

*  Kitchen_Essential = microwave, oven, refrigerator, kitchen_essential
*  Bathroom Essentials = towels, bathroom_essentials

2.  Individual feature regression and graphical analysis to determine if the variables may be predictive of price.

We ran a regression analysis and scatter plot/trend line analysis on all the potential feature variables in the full_listings file to see which ones would expect to contribute to the prediction of the price.

link to notebook

In order to run the regression on neighborhood, we were required to change the variable from a label to a ranked number by average price.  We also looked at using the Log(price) because the distribution appears to be skewed rather than normal.  We also transformed the regression into the relationship between the neighborhood and the average price within that neighborhood in order to be able to get a linear model. 

![]()  link to graph of skewed
![]()  link to graph of log


![Average Price in Neighborhood by rank](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/NeighborhoodRegression.PNG)
The r2 from sklearn metrics - r2_score for this model is .9311 which is very high. 


In the collinearity matrix, we  noted that all the review variables were highly correlated with each other.   The regression analysis on the review scores only shows there is not a good correlation between the reviews and price so we dropped all the review variables.  

![regression review level vs average price]()





