![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

After developing and running our initial model, it was clear that additional data cleaning would be needed.  

1.  Ran multi-collinearity matrix

![](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/mlr_model/colinearity_matrix.ipynb)


Based on this analysis, we bucketed some amenity variables together

*  Kitchen_Essential = microwave, oven, refrigerator, kitchen_essential
*  Bathroom Essentials = towels, bathroom_essentials

2.  Multi-Collinearity of Review Ratings
We ran a separate multicollinearity matrix for just the full_listings variables.  


![multicollinearity for full listings variables](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/mlr_model/listing_feature_reduct.png)

This matrix clearly shows how all the review variables are highly correlated between themselves. 

 
3.  After bucketing the amenities and reducing the review variables to just the overall review score and number of reviews, we used the permutation feature ranking method on the randomforestRegressor to identify the most important features.  We selected a cut-off value of .005 contribution to importance and ran the RFR on the remaining features.  This resulted in similarly high r2 as before since these features did not contribute to the overall model.  

4.  Although this model gives good metrics, when we ran our application using these features, the results do not come out as expected so we are continuing our analysis of the variables to improve the results.  

5.  We ran a test for over-fitting on the original dataset which showed using the full depth of training, the MSE of the test versus train model were significantly different.  

![test vs train MSE full tree](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/mlr_model/Resources/Full_tree_mse.PNG)

However, when we reduced the training to "pruned" trees, the MSE of the test and training are much closer together.  So this demonstrates that letting the random forest train all the way down on all the variables will over fit the model.  

![test vs train MSE on Pruned tree model](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/mlr_model/Resources/Pruned_tree_mse.PNG)

This test was run both before and after feature reduction with similarly poor results.  We are now examining the data closer to see how best to resolve this issue. One issue we are beginning to identify is outliers or user input errors in the airbnb data itself. For example, this is a scatter plot of avg price within each number of bedrooms. The red circle identifies a listing that has 30 bedrooms, but is actually an apartment building, and each listing is a single apartment. 

![Price vs Bedrooms Outlier](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/price_vs_bedrooms.png)


