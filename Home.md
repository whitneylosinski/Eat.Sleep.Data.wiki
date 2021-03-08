![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

# Welcome to the Eat.Sleep.Data Wiki!

Have you ever thought about creating an AirBnb in your home but wondered how much money you could get for it?  Well, this app solves that problem for you.  Just use the drop down lists to select the neighborhood where your home is located and identify the amenities you will provide and the app will produce the expected rental rate you might receive.  This app currently works for Nashville, TN neighborhoods but can be expanded to include other cities.  

This wiki will document the process our group used to develop this app.  

Table of Contents:

### [Project Proposal](https://github.com/whitneylosinski/Eat.Sleep.Data/wiki/Project-Proposal)

### [ETL](https://github.com/whitneylosinski/Eat.Sleep.Data/wiki/ETL)


1. Extract  
   * Data Exploration - description of source of data
2. Transform  
   * Decision process of what to keep and what to discard
   * Data Cleaning
3. Load  

### Database Integration

1. [Data Hosting](https://github.com/whitneylosinski/Eat.Sleep.Data/wiki/Database)
   * Data are hosted through Heroku Postgres
   * Raw data were uploaded to Postgres table and pulled through coding to perform ETL
    
2. [ERD](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/ERD_Diagram_Eat_Sleep_Data.png)
   * Includes at least one join using Postgres (not python/pandas)
   * Includes at least one connection string (SQLAlchemy)

### [Machine Learning Model Development](https://github.com/whitneylosinski/Eat.Sleep.Data/wiki/Machine-Learning-Model-Development)

*  Pre-Processing Data - description
*  Description of how data was split into training and testing sets
 
First pass Test preliminary ML models
*  Explain selection of model choice limitations and benefits
*  Multiple Regression on all data

ML Model fine tuning
*  Explain changes in model choice if there was a change between Seg 2 and 3
*  Description of how the model was trained
*  Description and explanation of confusion matrix and final score
*  How the model addresses the problem we are solving
*  Statistical analysis

### [Feature Selection](https://github.com/whitneylosinski/Eat.Sleep.Data/wiki/Feature-Selection)

Clean data after preliminary ML run
*  Colinearity matrix
*  Description of feature engineering and selection with team's decision process



### [Dashboard](https://github.com/whitneylosinski/Eat.Sleep.Data/wiki/Dashboard)

*  Development technology
*  [Flask Integration](https://github.com/whitneylosinski/Eat.Sleep.Data/wiki/Flask-App-via-Heroku)
*  How Published and how to use

Lets put the web app link in that picture

### Presentation

[Eat.Sleep.Data on Google Slides](https://docs.google.com/presentation/d/1Zc1F9oELCDqSdckrNKxSkt8MXX__JlBjGESOXU5EHIo/edit?usp=sharing)




