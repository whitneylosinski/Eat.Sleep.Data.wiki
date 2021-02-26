![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

# Extract

Once the team decided on the Airbnb project, all members researched potential data sources online.  During this search, the following was discovered:

*  The Airbnb API is no longer available to developers so we had to look elsewhere.
*  The original Kaggle data we thought we could use was limited in scope to a few west coast cities and a very limited number of features.
*  The "Inside Airbnb" website provides actual Airbnb data that is compiled from the Airbnb website.  The data is verified, cleansed, analyzed and aggregated by the open source website. (http://insideairbnb.com/get-the-data.html) 

The team initially thought we could incorporate attractions and events near the Airbnb listings in order to see if there is a correlation in price with the proximity to these attractions.  After investigating the data and resources needed to do this, we decided that using the neighborhood variable in the Airbnb data would suffice for this project.  The programming required to take in actual street addresses and measure the distance to the attractions and create that additional data point is beyond the scope of the time frame of this project.  

Based on the data available and time limit for the project, the team decided to use the Inside Airbnb data and limit it to Nashville, TN.  The Airbnb data downloaded from "Inside Airbnb" includes the following data sets from the Nashville data compiled on January 14, 2020:

1.  **listings_full.csv** - Includes nearly 6,000 Airbnb listing for Nashville with 106 columns describing different features of the listing, including one column with a list of all the amenities included in the listing.  This was a zipped file that we have unzipped and saved as a csv in our Resources Folder.
2.  **neighborhoods.geojson** - Includes geojson data for mapping the neighborhoods that are listed in the data.  This file is used for a map of the neighborhoods on the Web app.
3.  **calendar.csv** - This file lists the listing prices by date for each listing id.  It will be used to test seasonality of price and variability between weekdays or weekends.   

The other data sources explored but ultimately not used, are as follows:
1. **reviews_full.csv** - This dataset was also from the InsideAirbnb website.  It contains detailed reviews of the locations but since the listings_full includes the review scores, we decided not to incorporate this dataset into our model.
2. **Kaggle US Airbnb Open Dataset** - Contained over 218,000 listings from Airbnb in 2020 with 17 features for each listing including host information, location, room type, price, minimum number of nights, reviews, availability and city. This dataset was rejected due to the very limited information on amenities and other features. (https://www.kaggle.com/kritikseth/us-airbnb-open-data)
3. **opendatasoft Airbnb Dataset** - Includes nearly 500,000 Airbnb listings from all around the world between 2015 and 2017. This dataset was not chosen because the team wanted to use more current data. (https://public.opendatasoft.com/explore/dataset/airbnb-listings/table/)
4. **Weather data** - Weather was considered as an additional impact on the suggested price but the team decided to look at seasonal trends rather than weather for the model. (https://openweathermap.org/history)
5. **Tourism data** - Tourism trends were also considered as an additional impact on price but the team decided the calendar.csv data from Inside Airbnb would already account for seasonal tourism trends. (https://www.visitmusiccity.com/, https://opentripmap.io/product, https://www.songkick.com/developer/upcoming-events-for-metro-area & https://data.tn.gov/dataset?organization=department-of-tourist-development)

Before initial cleaning, there is a total 5,998 rows and 106 columns of data in the Airbnb full_listings dataframe:
   ![full_listings_df](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/full_listings_df.png)

# Transform

The first steps to transforming the data were cleaning the datasets and extracting the specific data that we needed for our analysis.  This included eliminating non-relevant columns from listings_full.csv and calendar.csv, parsing out the amenities listed in the amenities column of full_listing.csv, and extracting the month and weekday/weekend classification from each of the dates in calendar.csv.  A description of each process is below.  We decided to keep as many variables as possible in our clean dataset to run through our initial Machine Learning model and do additional data investigation and transforming after we see the results.  

1. <h3>Eliminating Non-Relevant Columns in full_listings:</h3>

   The full listings data was reviewed and the following features were eliminated:
    * Descriptive variables
    * Photo variables 
    * All other links (eg. listings_url)
    * Host names
    * Street names
    * Calculated fields
    * Market / Country (since only Nashville is only market being used)

   The number of null values were determined with the remaining data columns and the following features were dropped:

    * Weekly price - 5533 rows with null values
    * Monthly price - 5608 rows with null values
    * Square feet - 5979 rows with null values
 
   The remaining steps were conducted to have consistent data: 

    * Convert price from object data type to float and remove "$" and ","
    * Fill nulls with Zeros
    * Create new variables to determine if a host has received reviews or not - this is because there are a lot of records with no reviews.  Since the review rows with no review end up with NaNs, we had to make sure that putting a 0 in for these NaNs would not count as a 0 review.  Further investigation of the data showed that the ratings went from 2 to 10 so the only 0s would be the ones we are filling in for the NaNs.  By creating this "is_review" variable, we will be able to know if this is causing a problem anywhere.  
    * Create new variable to determine length of time a host has hosted airbnb since the last data scraped date.  This allows us to drop both the scraped date and the Host since date in our MLR model.  
    
    The cleaned dataframe reduced the size from 106 columns to 33 columns.
     
    ![full_listings_df_cleaned](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/full_listings_df_cleaned.png)
   

2. <h3>Parsing out Amenities:</h3>

   Parsing the amenities was done by first extracting the 'id' and 'amenities' columns from the listings_full.csv file and putting them into their own separate dataframe called amenities_df.  After reviewing the amenities dataframe, it was clear that the data was not in a usable format that could be run through our machine learning model.  The data was in the form of a list and the format of each list item was inconsistent.  Some items contained brackets, quotes, parenthesis, etc.  

   ![amenities_df](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/amenities_df.png)

   To clean and standardize the data, we converted all of the text to lowercase letters, replaced all spaces with underscores, and removed all special characters.  This ensured that when the data was parsed, there wouldn't be any amenities that were split into two columns due to differences in capitalization or special characters.

   ![amenities_df](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/amenities_df_cleaned.png) 

   With the lists of amenitites cleaned, the data was parsed by iterating over each row of the dataframe and splitting the amenity list in each row at every comma.  We then used a for loop and the `.loc` function to determine if each amenity was in the list for each row.  If it was in the row, it was assigned a value of 1.  By default, if it was not in the list it was given a NaN value.  We then used the `.fillna` function to replace all of the NaN values with zeroes.  The final step was to drop the original 'amenities' column, review the dataframe to make sure the parsing worked, and then upload the dataframe to our PostgreSQL database.  However, when uploading the data, we got an error that one of the columns did not have a name so we had to go back and drop that column as well.  The unlabeled column was most likely an error in the data where there were two commas together with no amenity listed between them.

   ![amenities_df_split](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/amenities_df_split.png) 
 
3. <h3>Extracting Calendar Data:</h3>

   The calendar year data file includes columns:

   * listing_id - this is the Airbnb location listing ID that matches up with the ID on the full_listings.csv file
   * date - the data is every day in the calendar year scraped.  It shows the current price on the day of the year so there are 365 entries for each listing_id
   *  available - boolean t/f - this column is dropped since it is not relevant to predicting the price
   *  price - this is the price that matches the listings_full price 
   *  adjusted_price - we don't know exactly what this is but is only different from "price" on a few locations so we dropped this column
   *  minimum_nights - this was dropped because it is not relevant to the prediction
   *  maximum_nights - this was dropped because it is not relevant to the prediction

   After reducing the file to just the listing_id, date and price, we reduce the file again to categorize the days of the week into weekday versus weekend date.  While many locations do not vary their day-to-day pricing, there are many who do. For those that do vary pricing by day, it is clear that the different pricing occurs on Friday/Saturday versus all other days.  With this in mind, we created new variables to identify whether the date is a weekday or weekend.

   We also created a new variable to indicate the month of the rental.  This is in order to see if the price varies due to seasonality.  In the end, the file is reduced from over 2M records to 143K records with entries for each listing_id for weekdays and weekends in each month.  We also renamed the 'listing_ID' column to 'ID' to match the other files as this is our key variable for merging the files. 

# Load
   After the data was cleaned and transformed to fit our needs, the cleaned tables were uploaded into a PostgreSQL database hosted on Heroku.  Below is the Entity Relationship Diagram (ERD) for the database.

![ERD Diagram](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/ERD_Diagram_Eat_Sleep_Data.png)


