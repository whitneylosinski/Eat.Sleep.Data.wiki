![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

After developing and running our initial model, it was clear that additional data cleaning would be needed.  

1.  Ran multi-collinearity matrix

![](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/mlr_model/colinearity_matrix.ipynb)


Based on this analysis, we bucketed some amenity variables together

*  Kitchen_Essential = microwave, oven, refrigerator, kitchen_essential
*  Bathroom Essentials = towels, bathroom_essentials

2.  Individual feature regression and graphical analysis to determine if the variables may be predictive of price.

We ran a separate multicollinearity matrix for just the full_listings variables.  


![multicollinearity for full listings variables](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/mlr_model/listing_feature_reduct.png)

This matrix clearly shows how all the review variables are highly correlated between themselves.  The regression analysis of the review variables shows that not only are they all correlated together, but they are not correlated with the price.  Therefore we dropped all the review variables.  


We ran a regression analysis and scatter plot/trend line analysis on all the potential feature variables in the full_listings file to see which ones would expect to contribute to the prediction of the price.

![regression review level vs average price]()

link to notebook

In order to run the regression on neighborhood, we were required to change the variable from a label to a ranked number by average price.  We also looked at using the Log(price) because the distribution appears to be skewed rather than normal.  We also transformed the regression into the relationship between the neighborhood and the average price within that neighborhood in order to be able to get a linear model. 

![]()  link to graph of skewed
![]()  link to graph of log


![Average Price in Neighborhood by rank](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/NeighborhoodRegression.PNG)
The r2 from sklearn metrics - r2_score for this model is .9311 which is very high. 









