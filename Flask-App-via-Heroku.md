![logo](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/logo.png)
<img src="https://www.huttonhotel.com/images/hero/partial/dt-broadway.jpg" width="280" align="right"/>

To make the Airbnb prediction model into a functional product, a Flask app was developed and deployed via Heroku. 
Here is a link to the production version of the web app: [Production Web App](https://airbnb-price-prediction-pro.herokuapp.com/) [TBD]

## Required Components
1. index.html - [Dashboard](https://github.com/whitneylosinski/Eat.Sleep.Data/wiki/Dashboard) structure and formatting
2. app.py - Flask App and Webpage Routes
   - This file is where the Flask app is initiated and routes are defined. The default route takes the user to the Dashboard page. There is a second version of the default route defined with the argument "methods=['POST']" declared. This tells the Flask App that the user has the ability to submit data via the web form. Within this route function, the user inputs are pulled from the web form using their "name" as specified in the html file. The function calls the model prediction function from the airbnb_price_predict.py file, and returns the result of that function back to the html file.

     ![alt text](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/app_py_form_function.png "App.py Form Route")

3. airbnb_price_predict.py - Transform inputs and run model prediction
   - This python script contains a function to load a saved model (.pickle), take and transform inputs for the model as arguments to be used as features, and predicts the price based on these inputs.

     ![alt text](https://github.com/whitneylosinski/Eat.Sleep.Data/blob/main/PNGs/py_predict.png "predict.py script")

4. Procfile - Heroku required file