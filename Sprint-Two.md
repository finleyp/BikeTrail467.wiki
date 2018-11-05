# Sprint Two Report (Prepared by: Sam Carson, Braedin Hendrickson, Patton Finley)

## Intended Progress: 

### Database Implementation  
A major goal for sprint two was to implement a working database for our application that would allow the user to save trails that they made to a database and then have any other load them in. We were not planning on finishing the entire database at this point of time but have it working and set up at least.

### Static map updates   
Another major goal for sprint two was to update our static map by adding markers to them and making sure that they display trails properly.

### User Interface updates  
Another major goal for this spring was to overhaul the user interface. This came with a lot of small things to do from making the user interface more aesthetically pleasing to ensuring that all the right stats were displayed and in what areas on the main screen. 

### Saved Trails List View
The last major goal was to implement a listview in order to see all the saved trails. The list view was going to show the static map of the trail, an altitude changes graph, and some statistics about the trail. The list is also used to allow deletion of the saved trails.

## Progress Reflection:   

### Database Implementation  
Working with the database was rather easy going once it was up and running for the first half of progress on it. We choose to implement a firebase project database and currently it saves all trails that users create with a unique trail ID. In the future we plan on letting the user choose if they would like to save their trails to the database. For loading from the database it was a bit more a struggle due to how querying works in flutter. We are able to get the information from the database but need to create a work around to parse the data out.

### Static map updates   
The static map updates that we implemented involved adding a start and end icon onto the static map to show where a trail started and where a trail ended. This is to help the user see a trail and where to go to start. Next we realized that a static map had an upper limit for how many points that it could hold for a polyline and created a function that would go through and remove points to make the line fit on the static map while still correctly displaying the trails.



### User Interface updates  

The user interface has had a lot of work done to it this sprint. First and foremost it has been reorganized to fit the users need by adding the speed at the top of the app and then other important stats below it. Under those we added in the buttons for maps, trails, start recording and save. The user interface now has a working timer and has accurate speed pulls for both current and average speed. In the top right corner of the app there is a settings menu that allows the user to switch between a light and dark theme, speed in mph or kph and distance in meters or feet.

### Saved Trails List View
The listview interface was an important part of this sprint and helps make the application into something more usable. With the implementation of the listview we were able to delete trails that have previously been saved. It also allowed us to open a trail directly on the map. The last thing that we were able to accomplish was showing the statistics for each trail.




## Problems Encountered:

### Database issues

Throughout this sprint we have encountered issues with the database. This is because the first plugins we attempted to use either did not work with the current flutter or did not support what we were attempting. After we switched to firebase we have had less issues but still are running into some due to the plug in still being developed. For example the api says that datasnapshots should have multiple functions but when we implement one it only has a toString method and getters for the key and value store. The other issue we ran into is how to query information from a database one at a time. Currently we can query everything but would like to be able to just get one item from the database at a time without getting them all.

### Flutter updates

At one point of time through this sprint flutter had an update which caused our app to stop because the update was crashing the plugins we were using. Since then it has been fixed but while it was not we had to figure out how to downgrade flutter to the last version and make sure our dependencies were still correct to be able to run and compile our app.







### User Interface issues

The first part of the user interface was layout, our attempt was to make a dashboard look that was easily readable from a glance, this ment organizing everything and giving size priorities to items we wanted seen quickly, this took a good portion of time when trouble shooting the design to lay out out app we added padding, containers and sub widgets to add layout, this was a slow process every item added usually would warrant a an app reload, this was time consuming, and if the margins overlapped it would break and part or all of the app would not display without much if any errors displayed.

Our first iteration of the user interface we hardcoded the fonts color, later we discovered that there was a theming mechanism that we could implement to easily change the colors of the app through a toggle switch in the settings.


## Projected Progress: 
Overall, we were able to complete all of out intended goals for sprint two. We were able to flush out the user interface to friendly easy to see and aesthetically pleasing design along with a Listview that is built from the maps saved on the device. One item that we struggled with was getting the database working, working with firebase and converting our map objects to a compatible Firebase object. Overall we were able to implement what we were targeting for this semester

## Update of burn down chart:

[[screenshots/sprint2burndown.png]]

## Conclusion: 

Throughout Sprint two Team Bike Trails have accomplished all of the current Sprint goals. The only goal we might have slipped up on is full database implementation but we were thinking it would take more than one sprint to complete. Overall we have fine tuned the way the bike trails app works from what the user sees in the front end to the back end with a database. 

In Sprint three we are looking forward to finishing the database, creating a user interface for when riding a trail, and improving on methods implementations of functions. We are also hoping to attempt a layout over a nonstatic map.

































## Appendix I

A look at our older UI (Top row) versus our new UI (Bottom Row).

[[screenshots/UI photos-1.png]]


