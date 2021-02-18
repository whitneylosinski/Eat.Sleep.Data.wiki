## Machine Learning Model Development

1.  Dropped the following variables for first pass:

*  Long
* Lat
* Price - used price from CY dataset rather than full listings
* host since
* date scraped
*   These two are combined into the variable days hosting by taking the difference between them.

After merging by ID, dropped ID since it is a unique identifier

Used label Encoder to transform variables

target y = price
x = all features except price

Dropped price
Now Scaled