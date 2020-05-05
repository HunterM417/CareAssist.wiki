## Background
We have two major interfaces to connect, along with a database for user information storage.  We will quickly go through the design for each of these pieces and how they interact with each other.  We have _uni-directional flow_ for our project.  Data flows from the source (our watch), through our data store (the database), and is visualized in our web interface.  While we had originally discussed a backward flow for reminders to our patients, we decided this was not mission-critical in our initial scope.

## Wearable
The wearable is the source of data.  The wearable utilized WearOS to generate heartrate, accelerometer, and location data about the user.  The WearOS sensor suite could be further used to collect more data on the users, but this simply wasn't necessary for the purposes of our project.  Polar (the watch manufacturer) also provides an API which could have been useful but was, again, not necessary for this project.

## Database
Our database implements a simple data store (via MongoDB) for all of our patient data.  The UUID of the watch allows our database to receive POST requests from the watch and store them as data points that will be accessed by the web interface.

## Web Interface
The Web Interface was built as a data visualization tool for data coming from our wearable.  As the wearable is producing data, this data is posted directly to the database, which is then read by our web interface.  Our interface allows for basic patient management and record-keeping, but its main function is as a data visualizer for our watch data.  Users will be able to visualize heartrate, location, and accelerometer data.