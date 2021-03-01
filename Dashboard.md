![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>


The dashboard is the user interface of the project so the team wanted to make an easy to use, visually appealing web page that catches the eye of the user.  The initial design idea was for the dashboard to contain the follow features as shown on the schema below:
   - Header: space at the top of the page to include our team logo and any links
   - Jumbotron: an appealing picture of Nashville that catches the users eye, possibly with a description of what the app does
   - Map: for the user to determine which neighborhood their rental is located in
   - User Inputs: where the user selects all the features of their short-term rental 
   - Button: to initialize the calculation for the suggested listing price
   - Output: where the listing price is displayed after calculation

  ![dashboard_schema](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/dashboard_schema.png)

The layout of the dashboard was designed using HTML5 and Bootstrap.  The map was incorporated using a Mapbox API and JavaScript. 

The map feature of the app contains outlines of the different districts of Nashville area as defined by Airbnb's district GeoJSON coordinates data. The idea for the map is that the user will enter the address of their rental, this will be run through geocoder to get the latitude and longitude of the location, which will then drop a pin on the map so the user can see which district their location is in.  They will then select the district through a drop down box since we do not have time to develop the technology to determine the neighborhood based on the address.

Other inputs that the user will select include how many people their rental can accommodate, the number of bedrooms, number of bathrooms, if they charge a cleaning fee, etc.  Some of the inputs will be drop down boxes where the user chooses from a list of options and some will be checkboxes where the user clicks the box if their listing contains the feature or leaves the box empty if it does not.  The team is still working to decide which specific features of the rental listing need to be included for calculating the correct price, but will add the necessary features as needed.

After working on the webpage and bringing our schema to life, the team decided to make a few minor changes to the layout of the page, such as eliminating the header, layering the logo over the dashboard and adding a description box at the base of the jumbotron that describes what the app does.  The resulting dashboard is shown below.  Again, the user inputs will change once the team has decided on which features are important to the model for calculating the price.

![preliminary_dashboard](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/preliminary_dashboard.png)