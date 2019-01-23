# Background:

In this problem, we are given a list of users along with their demographics and their web session data.  We will be predicting which country a new user's first booking destination will be. All the users in this dataset are from the USA.

There are 12 possible outcomes of the destination country: 'US', 'FR', 'CA', 'GB', 'ES', 'IT', 'PT', 'NL','DE', 'AU', 'NDF' (no destination found), and 'other'. Please note that 'NDF' is different from 'other' because 'other' means there was a booking, but is to a country not included in the list, while 'NDF' means there wasn't a booking.

# Approach : 

_**Libraries Used**_:
"gains","e1071","xgboost","tidyverse","ggplot2","mltools","data.table","nnet","caret","FNN","gmodels","MASS","randomForest","DiscriMiner"

## Data Visualization:
Tools used: Tableau,ggplot2

Following are some of the plots that helped selecting features:

![timetosctivevscountry](https://raw.githubusercontent.com/TrueCoder1/Airbnb-New-User-Pred/master/plots/Time%20To%20Active%20vs%20Country%20Destination.png)
![FirstActivevsUsers](https://raw.githubusercontent.com/TrueCoder1/Airbnb-New-User-Pred/master/plots/First%20Active%20Year%20vs%20Users.png)
![AgevsGender](https://raw.githubusercontent.com/TrueCoder1/Airbnb-New-User-Pred/master/plots/Age%20vs%20Gender.png)
![signupmethod](https://raw.githubusercontent.com/TrueCoder1/Airbnb-New-User-Pred/master/plots/Signup_method.png)
![genderdist](https://raw.githubusercontent.com/TrueCoder1/Airbnb-New-User-Pred/master/plots/Gender.png)

## Data Cleaning:
Tools used: dplyr, lubridate

* Removed fields _first_active_time_, and _data_account_created_ and created new feature _time_for_active_
* Modified _Age_ column into _Age_Bucket_ columns by adding age into buckets of 5 years based on plots.

## Feature Engineering

## Algorithms:

## Evaluation:

