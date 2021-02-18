## Data Sources

Once the team decided on the Airbnb project, all members researched potential data sources online.  During this search, the following was discovered:

*  The Airbnb API is no longer available to developers so we had to look elsewhere.
*  The original Kaggle data we thought we could use was limited in scope to a few west coast cities and only 2017 data.
*  The "Inside Airbnb" website provides actual Airbnb data that is compiled from the Airbnb website.  The data is verified, cleansed, analyzed and aggregated by the open source website.  

The team initially thought we could incorporate attractions and events near the Airbnb listings in order to see if there is a correlation in price with the proximity to these attractions.  After investigating the data and resources needed to do this, we decided that using the neighborhood variable in the Airbnb data would suffice for this project.  The programming required to take in actual street addresses and measure the distance to the attractions and create that additional data point is beyond the scope of the time frame of this project.  

Based on the data available and time for the project, the team decided to use the Inside Airbnb data and limit it so Nashville, TN.  

The Airbnb data was downloaded from "Inside Airbnb" and includes the following data sets:


1.  **listings_full.csv** - this was a zipped file that we have unzipped and saved as a csv in our Resources Folder
2.  **neighborhoods.geojson** - this file is used for a map of the neighborhoods on the Web app
3.  **calendar.csv** - this file gives the location prices by date for each location id and will be used to test seasonality of price and day of week variability
4.  **reviews_full.csv & reviews_summary.csv** - these contain detailed reviews of the locations.  Since the listings_full includes the review scores, we have decided not to incorporate these two data files in our model. 

![ERD Diagram](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/EDR_Diagram_Eat_Sleep_Data.png)


