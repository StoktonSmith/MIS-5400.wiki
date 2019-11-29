# NHL Team and Roster Data

## Data Acquisition and Loading
The database_connection.py is a file that creates a team and player table in our database, pulls data from the NHL data API (https://statsapi.web.nhl.com/api/v1/teams), and inserts it into appropriate columns in our AWS hosted database. We use an SQL Server as our DBMS.

## Flask Web App 
The flask_web_app.py hosts a flask web app which returns different types of NHL Data. You can do GET and POST requests and it will pull and write to the Database. 

## HTML Landing Page
The home.html file contains html and css code that modify the look of the home page and add helpful links. The home.html file must be in a folder named "templates".