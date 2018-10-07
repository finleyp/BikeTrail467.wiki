# Sprint One Report (Prepared by: Sam Carson, Braedin Hendrickson, Patton Finley)

## Intended Progress: 

### Map functionality  
One of our main goals for sprint one was to successfully track a trail recorded by the user and be able to view that trail on the map. At this point we were not yet concerned with connecting the user’s trails with a database. However, we did set the goal to save these trails in the local storage of the user’s phone.

### Saving trails  
Along with drawing the trails on the map we wanted to save each trail to the phone’s local storage. Saving the trails allows the user to record a number of trails and then view them when they open the map. We also planned to accomplish a saved trails list view that would let the user see a list of the trails, select one, and open the map directly to that trail.

### Dashboard/UI  
Our plan for sprint one was to provide a basic UI with a simple dashboard. We planned for the dashboard to show some basic statistics to the user such as current speed, elevation, and miles ridden while they recorded a trail.

## Progress Reflection: 

###  Map functionality  
The development of the map functionality was a little rough due to the learning curve of the map_view plugin. The map_view plugin also did not have a feature that we needed in order to draw the line on the map current to the user’s location. For this we used the geolocator plugin which had a much better location listener. In the end we were able to accomplish all of our set goals when it came to the map functionality.

### Saving trails  
The trail saving functionality was completed successfully. A user can record multiple trails, give them a name, and save them to the local storage of the phone. When the user opens the map view all of the saved trails are displayed on the map.

### Dashboard/UI  
The dashboard/UI was built without any issues. We were able to display some useful information on the dashboard such as a location update count, latitude, longitude, current speed, and elevation. Unfortunately, we were not able to display the miles ridden statistic, however we did build a settings menu that allows the units for the speed and elevation to be switched between metric and imperial units.


## Problems Encountered:


### First mobile application  
The first struggle, none of the members of the group have had mobile applications, and this was the first real experience designing building an android application ad thus we were learning design practices of how best to design a mobile application, for example we rean in to one of the functionalities was pulling the GPS eventually we ended up pulling it Asynchronous but this was the third iteration of the code, consuming much time learning about mobile development and more of our time redesigning the working code

### Plugin Functionality 
Another issue we ran into as a team, with research into plugins we originally thought map_view would contain most of the functionality that we would need to complete the application, we ran into a number of issues that slowed forward progress.
First issue, map_view did not allow the application to get gps coordinance when not directly viewing the map. This was problematic because we also were designing a dashboard view that was to assist the user, if the user was viewing the dashboard, the gps, speed and other information wasing available to the application and the dashboard would not update. 
Second issue we were looking to have control over the GPS, pulling location on demand along with other informations such as speed and direction, geolocator proved to provide many of these things

### Gitignore  
One of the major issues that slowed down the progress of our team was the Gitignore file. Due to the nature of mobile development, android studio generates hundreds of files, some of them are required to be included in the fileset that need to be shared to others that are on github. This especially problematic if some people are developing in a Windows environment and other are working in linux. As we developed the application, code would be pushed to Github and others would pull and find they could not run the application or some of the functionality was not working. We then would have to debug the situation to find it equally to be a problematic that that they had received files that should not be transferred from system to system and other times they did not receive files they needed to run the application. This was a recurring issue as the application expanded and evolved the group ahd to revisit the issue and this took a good majority of the groups face to face meeting time. 



	




## Projected Progress:  
Overall, we were able to accomplish all of our sprint one goals and partly accomplish some of the goals for sprint two. Due to the new plugin that was used for getting the users location, it is no longer necessary to increase the accuracy of the gps and build an algorithm to determine the frequency of location updates during sprint two. Since we have now removed two goals from our next sprint we have more time to finish the trail saving goal. This also allows us to focus more on updating the UI and implementing the database.

## Update of burn down chart:  
[[screenshots/Sprint1burndown.PNG]]



## Conclusion:  

Throughout Sprint one Team Bike Trails have accomplished most of the current Sprint goals. The main goals that were accomplished involved saving multiple trails into local storage, to load saved trails and display them on the map for the user, and then an updated user interface that allows the user to see some of their stats such as longitude, latitude, altitude and relative speed. Overall we accomplished all but one of the goals of the sprint, which was to have a list of saved trails displayed to be picked and loaded where currently we just have all the trails loaded.

In Sprint 2 we are looking forward to creating the database and attempting to implement it, finishing the last goal from Sprint one and making a more versatile user interface for the app.
