![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/Web_Page_Design/Resources/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="300" align="right"/>


# Extract

Once the team decided on the Airbnb project, all members researched potential data sources online.  During this search, the following was discovered:

*  The Airbnb API is no longer available to developers so we had to look elsewhere.
*  The original Kaggle data we thought we could use was limited in scope to a few west coast cities and a very limited number of features.
*  The "Inside Airbnb" website provides actual Airbnb data that is compiled from the Airbnb website.  The data is verified, cleansed, analyzed and aggregated by the open source website. (http://insideairbnb.com/get-the-data.html) 

The team initially thought we could incorporate attractions and events near the Airbnb listings in order to see if there is a correlation in price with the proximity to these attractions.  After investigating the data and resources needed to do this, we decided that using the neighborhood variable in the Airbnb data would suffice for this project.  The programming required to take in actual street addresses and measure the distance to the attractions and create that additional data point is beyond the scope of the time frame of this project.  

Based on the data available and time limit for the project, the team decided to use the Inside Airbnb data and limit it so Nashville, TN.  The Airbnb data downloaded from "Inside Airbnb" includes the following data sets from the Nashville data compiled on January 14, 2020:

1.  **listings_full.csv** - Includes nearly 6,000 Airbnb listing for Nashville with 94 columns describing different features of the listing, including one column with a list of all the amenities included in the listing.  This was a zipped file that we have unzipped and saved as a csv in our Resources Folder.
2.  **neighborhoods.geojson** - Includes geojson data for mapping the neighborhoods that are listed in the data.  This file is used for a map of the neighborhoods on the Web app.
3.  **calendar.csv** - This file lists the listing prices by date for each listing id.  It will be used to test seasonality of price and variability between weekdays or weekends.   

The other data sources explored but ultimately not used, are as follows:
1. **reviews_full.csv** - This dataset was also from the InsideAirbnb website.  It contains detailed reviews of the locations but since the listings_full includes the review scores, we decided not to incorporate this dataset into our model.
2. **Kaggle US Airbnb Open Dataset** - Contained over 218,000 listings from Airbnb in 2020 with 17 features for each listing including host information, location, room type, price, minimum number of nights, reviews, availability and city. This dataset was rejected due to the very limited information on amenities and other features. (https://www.kaggle.com/kritikseth/us-airbnb-open-data)
3. **opendatasoft Airbnb Dataset** - Includes nearly 500,000 Airbnb listings from all around the world between 2015 and 2017. This dataset was not chosen becuase the team wanted to use more current data. (https://public.opendatasoft.com/explore/dataset/airbnb-listings/table/)
4. **Weather data** - Weather was considered as an additional impact on the suggested price but the team decided to look at seasonal trends rather than weather for the model. (https://openweathermap.org/history)
5. **Tourism data** - Tourism trends were also considered as an additional impact on price but the team decided the calendar.csv data from Inside Airbnb would already account for seasonal tourism trends. (https://www.visitmusiccity.com/, https://opentripmap.io/product, https://www.songkick.com/developer/upcoming-events-for-metro-area & https://data.tn.gov/dataset?organization=department-of-tourist-development)

# Transform

The first steps to transforming the data were cleaning the datasets and extracting the specific data that we needed for our analysis.  This included eliminating non-relevant columns from the listings_full.csv and calendar.csv, parsing out the amenities listed in the amenities column of the full_listing.csv, and extracting the month and weekday/weekend classification from each of the dates in the calendar.csv.  A description of each proess is below.

1. **Eliminating Non-Relevant Columns:**

   When deciding which rows to eliminate, ...

2. **Parsing out Amenities:**

   Parsing the amenities was done by first ...

3. **Extracting Calendar Data:**

   To extract the calendar data ...

# Load
   After the data was properly cleaned and transformed to fit our needs, the cleaned tables were uploaded into a PostgreSQL database hosted on Heroku.  Below is the Entity Relationship Diagram (ERD) for the the database.

![ERD Diagram](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/EDR_Diagram_Eat_Sleep_Data.png)


