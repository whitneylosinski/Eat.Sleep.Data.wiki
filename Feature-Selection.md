##  FEATURE SELECTION

After developing and running our initial model, it was clear that additional data cleaning would be needed.  

1.  Ran multi-collinearity matrix

![multicollinearity graph]()

Based on this analysis, we bucketed some amenity variables together

*  Kitchen_Essential = microwave, oven, refrigerator, kitchen_essential
*  Bathroom Essentials = towels, bathroom_essentials

We also noted that all the review variables were highly correlated with each other.  So we did a regression analysis on the review scores only and found there is not a good correlation between the reviews and price so we dropped all the review variables.  

![regression review level vs average price]