Notes on the data:

Exploring the relationship between neighborhood and price using R

![](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/Mean_Price_by_Neighborhood.png)

There is a fairly big range between $100 - $300

Looked at density function to see if normally distributed:

![](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/Density_of_Mean_Price_per_Neighborhood.png)

the price is clearly not normally distributed across neighborhoods.  So the following is a graph of the density of the log(X)

![](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Betsy/Resources/Logof%20Price%20density.png)

This is closer to normally distributed so we may want to make our predictive variable Log (X) to see if that helps.

I ran linear regression on just the listing and Calendar year  (no amenities).  I used X.shape
X_new = SelectKBest(chi2,k=20).fit_transform(X,y)
X_new.shape

which is a feature selector built in sklearn to try and get best features.  The highest individual came out as only 9% R2 based on host days.  Increasing to k=20 increases the R2 to .50.  Changing y to log(y) increases the R2 to .57 which is similar to results including all amenities feature.

