![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

### To make the Airbnb prediction model into a functional product, a Flask app was developed and deployed via Heroku. 
### Here is a link to the production version of the web app: [Production Web App](https://airbnb-price-prediction-pro.herokuapp.com/) [TBD]

### Required Components
* index.html - Webpage
* app.py - Flask App and Webpage Routes
* airbnb_price_predict.py - Python functions for taking inputs, predicting price using saved model, and returning results
* Procfile - Heroku required file

### The web app will take several inputs from the user, such as # of people the property can accommodate, # of bedrooms, etc. These inputs will be fed into a python file which loads the prediction model and will return the best price for the user. 