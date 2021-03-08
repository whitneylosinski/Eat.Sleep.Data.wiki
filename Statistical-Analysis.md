![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

Notes on the data:

Exploring the relationship between neighborhood and price using R

![](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/Mean_Price_by_Neighborhood.png)

There is a fairly big range between $100 - $300

Looked at density function to see if normally distributed:

![](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/Density_of_Mean_Price_per_Neighborhood.png)

the price is clearly not normally distributed across neighborhoods.  So the following is a graph of the density of the log(X)

![](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/Logof%20Price%20density.png)

This is closer to normally distributed so we may want to make our predictive variable Log (X) to see if that helps.



We ran linear regression on just the listing and Calendar year  (no amenities).  I used X.shape
X_new = SelectKBest(chi2,k=20).fit_transform(X,y)
X_new.shape

which is a feature selector built in sklearn to try and get best features.  The highest individual came out as only 9% R2 based on host days.  Increasing to k=20 increases the R2 to .50.  Changing y to log(y) increases the R2 to .57 which is similar to results including all amenities feature.


Another problem with running the linearRegressor is that the independent variables should also be continuous but in our data sets, they are categorical or dichotomous.  The example above of the neighborhood reveals that this variable is categorical - the question asked of the model is which neighborhood does the data point belong to?  So we need to convert this to a continuous variable that is suitable for linear regression.  So to examine this, we created a linear regression file for all the full_listing variables individually.  

If we just take the encoded neighborhood_cleansed value and try to run a linear regression on that, we get the following scatter plot and very low R2:

![unranked](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/Neighborhood_unranked_reg.PNG)

However, just looking at the graph above, there is definitely a difference in price by neighborhood.  So now if instead of just taking the number name of the neighborhood, we rank them by the average price in the neighborhood, we now get the following linear regressions with R2 of 93%.

![ranked by average price](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/Neighborhood_ranked_reg.PNG)

Running this type of analysis through the others variables reveals that the "property_type" also requires ranking.  This variable is just names that get label encoded randomly.  Whereas ranking them by average for that property type also gives a good regression.  

![property_type ranked](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/Property_type_by_rank.PNG)

the R2 from this ranking is 0.50.  This graph reveals that there is an outlier amongst the property types.  It turns out that there is one very large villa in the airbnb listings that is an outlier in many ways that shows up in the amenities as well.  

So another cleaning of the data will include:

*  neighbourhood_cleansed - map to rank, or OneHotEncode, or use lat/long distance to downtown Nashville
*  property_type - map to rank or OneHotEncode
*  accommodates - has .95 R2 as is
*  bedrooms - no correlation - drop this  R2 .02 - correlates with accomodates
*  review_scores - A look at all the review score variables shows there is a lot of multicollinearity.  The overall review_score_rating has a low R2 at .14.   The review_score_value however has a correlation at 0.46.  We also recognize that the rows with no reviews have been set to 0 so that value should be looked at differently than the other ones.    The review_scores_value is negatively correlated with price because people who rent them feel they are getting more value from the lower priced airbnbs.  For now we are going to remove all review scores because the app is intended for new airbnb listers who don't have a score.  (although the input value for this could be 0)
*  review_scores_cleanliness - has negative correlation - the higher the score the cheaper the price.  This doesn't make sense so best to remove all review scores.
*  is_business_travel_ready - all the same value so drop this
*  has_availability - all the same value so drop this
*  require_guest_profile_picture and  require_guest_phone_verification - only 42 entries out of 6,000 so drop  
*  days_host - no correlation so drop this 
*  Cleaning_fee - positive correlation, about 397 have NaNs so filling this in with 0 assuming no cleaning fee
*  security_deposit required - correlated, 960 have missing values so filling with 0 and assuming no security deposit
*  bathrooms - highly correlated
*  host_listings count - correlated
*  bed_type - correlated
*  cancellation policy - correlated
*  is superhost - correlated
*  room type - correlated

2nd Cleaning data set will include the drops and keeps from this list.  

Ranking - will Onehotencode neighborhood and property-type by average price.

The ranking of these fields does not help the regression because there is still a high variability within neighborhood - very large Standard Deviation compared to the Mean.  When running the first graph above, although the means seem to be highly correlated to neighborhood, the variance is very high within the neighborhoods.  Random Forest will probably be the best model for this data since so many variables are categorical. 

OUTLIER ANALYSIS

We believe the random forest is being driven by some outliers in the data.  We have found several instances where the data cannot be correct and want to see if there is some python based methodology to identify these.   Outliers can be caused by variance in the data or by a mistake made in entering the data or collecting the data.  If we can identify the mistakes, then we can delete the rows or ignore them but if it is variance then that can remain or be handled some other way.  

A deeper look at the data has revealed quite a few anomalies that make it difficult to get a good model.  First of all, the price itself is not consistent across listings.  Some are for a month and some are for only a few guests with an additional guest charge.  Since this is not consistent, this dataset may not be the best one to use for this model.  A better dataset would include actual sold price and actual number of guests.  Even after correcting many of the data errors, this advertised price data has such high variability within classifications that the machine learning model will never perform at very high levels.  

The biggest mystery in the analysis of the results is why the variable # host listings comes up at the top of the feature contribution list.  This number represents how many listings the host for an individual record in our database has across the whole Airbnb platform.  It does represent perhaps how experienced a lessor the person is.  However, we found huge data errors for the three biggest lessors that should be corrected.  The majority of people who list on Airbnb have only 1 listing but there are 3 with over 1,000 listings and that variable is carrying the weight of the whole model.  So the question is why and is it real.  We have yet to answer this question.   