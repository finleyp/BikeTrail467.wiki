# Sprint Three Report (Prepared by: Sam Carson, Braedin Hendrickson, Patton Finley)

## Intended Progress: 

### Database

Finishing the database was a major feature of this sprint.  Going into the sprint we had been able to send to the database and store information then pull it back down but not properly display the information. Finishing the database entailed being able to load trails from the database to the users device, give a sign in option to backup trails privately and to only load trails that would be around where the user is currently at. 

### Riding Trail

One of the features that we planned on implementing was the ability to ride an already saved trail. This would allow a user to ride a previous trail and update the statistics for that trail.

### Layout over non static map

We planned on having a layout that would display over the non static map. The goal of this layout would be to allow the user to start and stop recording from the map screen.

## Progress Reflection:  

### Database 

With the database we were almost able to fully complete it. We have it working properly with saving trails to the database in different sections based off if its public or private. The app also works correctly with loading trails from the database and putting them into the correct list to display. Finally with user login we are able to let a user login with google and save their trails privately based off their firebase authentication number. These trials are used as a backup method in case the user gets a new phone or want to login on another device it will download the user trails so they aren't lost.

### Riding Trail

We were able to successfully accomplish this feature. The user can go to the list of saved trails and select the “Ride Trail” button. This will bring them back to the dashboard screen and begin tracking the location. Upon completion of the trail the user statistics will be updated for the trail.




### Layout Over non static map

We did not attempt this feature. Doing a layout over the map is not possible with the map_view plugin that we used. Up until the end of sprint 2 this was the most prominent map plugin available and had the features that we needed, then Google finally released their own map plugin. The map_view plugin was not built as a widget and therefore could not be placed into the widget tree that Flutter uses to display content on the screen. This resulted in a decision between foregoing the overlay or trying to switch to Google’s new plugin. We decided that the overlay was not worth the effort at this late stage of development.

## Problems Encountered:

### Code Refactor of widgets

Due to implementation of the lower navigation bar and how the navigation bar works the navigation bar can display widgets based on what button on the navigation bar is selected we found the need to refactor the main class into multiple widget classes having one widget for the dashboard, and the tralils_list. Otherwise if the dashboard was not a widget we could not return to dae dashboard screen once another item is selected.

### Database hierarchy 

One issue we ran into was recreating the database hierarchy and how it worked. Originally we just had one section for trails. We released that we needed to be more specific with how we were loading trails when we created back ups for user and had to delete all of our trails when we created the new hierarchy of the trials. Figure 1 in the appendix shows our current hierarchy were the first segment is public trails with a trail object opened in it. Then the other segments after that are private trails based off the firebase authentication given to the user. 

### Loading trails based off location

Attempting to load trails from the database based off location became a bigger issue than we thought it was going to be. We tried to use plugins with geocoding to base the location of the trail off of and them save them as part of the trail or as a separate branch in the database. With this we ran into that we would have to geocode all the locations in as we saved trails which created issues with a database and spelling of words or how specific people got based on their location. Next we discussed determine if the trail was within a radius based off the starting point of a trail and the user location using longitude and latitude but this decided against it as the overhead would still be pulling all the public trails from the database to compare them and determine if they should be displayed.

## Projected Progress: 



### Google Play Store

One of our goals for our team is to see if it is possible to get our app up on google play for the presentation day along with our poster we would like for the viewing audience to be able to download the app and try it as they are looking at the display.

## Update of burn down chart:

[[screenshots/sprint3burndown.png]]

## Conclusion: 

In Sprint 3 we were able to accomplish most of our intended goals. The two goals that we did not accomplish were both somewhat not feasible. With the current state of the Flutter SDK and the plugins that accompany Flutter it would have been very difficult to accomplish both of these goals this late in our development process. We also faced some issues with the rest of our features but we were able to figure it out. Overall, we believe that Sprint 3 was successful and that we have a fully functional application to publish to the Google play store.










## Appendix:
Figure 1 Database Hierarchy  
[[screenshots/dbtrails.png]]  


