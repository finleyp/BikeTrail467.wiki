# Final Report

#### Prepared by: Patton Finley, Braedin Hendrickson, and Sam Carson

## Abstract
Bike Trails is a cross platform mobile application for recording, sharing, and riding bike trails. The goal of the application was to provide a way for users to find trails near them while also providing useful information while riding and a way to look back on previously ridden trails. Important features of the application include a live view of speed, distance traveled, and time along with viewing statistics, sharing trails, and riding saved trails. The trail sharing feature is accomplished by users recording a trail and choosing to share it publicly, all users will then be able to view that trail on the map, save it, and ride it.

## Introduction
Say you are on vacation or have recently moved to a new area regardless you are unfamiliar with the surrounding area and you are an avid biker. This would be a problem for most nature trails are in obscure locations and are usually not clearly marked. Our app solves this problem with a database of trails that is crowd sourced and an app what uses the users GPS(global positioning system) that would conveniently help the user navigate to the start of the trail.  Most local trails if recorded may only be recorded on a webpage data base our app also helps the user because they are using a mobile application and therefore is portable and can take it with them while they ride. Another component that is useful is our app trails are crowd sourced, this means if the user knows of a good place to ride a bike he or she can record the trail and share it with the other users of the app.

## Bike Trails

### Flutter
Bike Trails was developed using the Flutter SDK in order to build a cross platform mobile application with a single codebase. The application is written using the Dart programming language and then compiled natively to IOS and Android. An advantage of using Flutter is the ability to have fast prototyping with the hot reload functionality that allows you to make changes to your code and reload while it is running. This allows you to develop faster since changes can be made in a matter of seconds.

#### Map
When we began building our application there was no native support for the google maps API. Instead we had to use a third party plugin called map_view that provided the ability to continue writing in Dart exclusively by handling the separate IOS and Android google maps APIs for us. Unfortunately, map_view did not fit into Flutters widget scheme so we were unable to build any UI around the map. However, we were able to add markers and polylines to the map. As shown on figure 1 we used markers to display the starting location of all public or saved trails on the map, when the marker is clicked the trail will display as a polyline along with an information box with the trail name and total length. The map is also used during trail recording and riding, if a user opens the map during a trail recording they will be able to see their location along with a real time polyline drawn on the map. During a trail ride the user will see the entire trail and their current location.

[[screenshots/figure1.png]]  
_Figure 1: Map view of a trail_

#### UI Design
The main part of the application is made up of 4 screens and a bottom navigation bar. The 4 main screens can be found in figure 2. The first screen is the Dashboard, it is used to display real time statistics when a user is recording or riding a trail such as the current speed, time, and distance traveled. The second screen is the Map which will typically display all of the public trails and saved trails with a marker. However the map screen will change when a user is recording or riding in order to zoom to the users location, follow the user, and display a polyline of the trail being ridden or draw the polyline as it is being recorded. The next screen is the Public Trails, this is a listview made up of a card for each public trail on our database. The card shows the name of a trail, a static map of the trail, and a heart icon. The card can also be expanded to show the statistics of the trail which include a chart showing elevation changes during the length of the trail, the time, speed, and elevation at a given point on the trail, the overall length, the best time, and the average speed. The heart icon can be used to save the trail, which brings us to the final screen Saved Trails. The Saved Trails screen is another listview that contains all of the same information as the Public Trails screen but is only displaying the trails that you have saved. From this list view you can also select the Ride Trail button for a specific trail to initiate the trail riding feature. All trail statistics will then be updated when the trial is finished. We also wanted to make the application customizable for the user so we added a settings menu that allows you to change the units for speed and distance, change the theme between dark and light, and show some additional information on the dashboard. The settings menu can be seen at figure 3.

[[screenshots/figure2.png]]  
_Figure 2: Main Screens_ &nbsp;&nbsp; _Figure 3: Settings Menu_
#### Saving 
A major component of our application was saving the trails that the user has created to their phone to be referenced later.  Doing this opened up more features for our application from being able to ride a trail, to saving the settings so on launch it loads in with the users selected settings. Creating save and load methods in Flutter is done by using a plugin called path_provider which determines the path on the local phone regardless if it is an Andriod or IOS device. Then we turn the trails into JSON objects and save them into local files with custom IDs based off the name of the trail. From there when the user choose to view their trails the application is able to load these JSON objects into trails and display them in a list. From this list we give users the ability to delete the trails from their device by swiping the trails.  

### Firebase 
Our application is using a Firebase Realtime Database to store and maintain the public bike trails for all users. This database also holds all of the private bike trails for users that have signed in to sync their bike trails. 

#### Database 
Due to using flutter to write our cross platform application we had to register the both the Android app and IOS app that flutter creates with our Firebase database. To do this we had to add a JSON from Firebase for the Android application to interact with alongside with importing the Firebase APK and importing them in the flutter pubsec.yaml that contains all the dependencies for our application.  After that we were able to create a reference to the database when the application is launched that allows the application and user to interact with our database in real time. The user is able to upload bike trails that they have created as public trails when saving them. The application handles this by taking the trail saving it into a JSON and uploading it to the public trails branch. With google sign in we allows the ability to back up their privately saved trails and sync them.

#### Structure 
The Firebase database holds information in a JSON tree format.The database holds one main branch called trails. This branch holds all the users branches and the public branch with these branches holding each trail which it self is a JSON. For public trails we use the custom ID we make for each trail to name the branch the trail is pushed under the public. Then for syncing the user trails privately we use the User ID provided with authentication to save the trail under their branch and no other information. This is to protect the user information. For a visual representation of the database please refer to figure 4. The trails objects that we upload and pull from the database are structured in figure 5. Structuring them this way allows us to easily turn them back into trails and display statistics about the trail.

[[screenshots/figure3.png]]  
_Figure 4: Database Structure 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
 Figure 5: Trail Structure_
#### Google Sign in
With the database we were able to incorporate google sign in into our application. To do this we use a two step authentication that first authentics the google users account and then authenticates it with our database. We keep the user information hidden from others and only display their names on the application to protect the identity of users. But using the google sign in allows us to create a private branch for each user that back ups the trails they have saved to their devices in the same format show in figure 4. These branches become a sync ability for users on sign in incase anything ever happens to their device or they delete the application and choose to come back to it later.

### Technical Growth
#### Mobile Application 
This is the first time any of our team worked on a mobile application, and is a complete first that we used flutter with the dart language to do so. This has been an invaluable resource to learn about the design, development, implementation and finally publishing of a mobile application.

#### Database Integration
This application has been a great way to learn about implementing a database on a large scale over a live network with unknown end users. This application has helped us develop our database skills anong with our security skills to insure that all user information is kept safe


## Relevant Ethical Principle

### Avoid harm.
We designed our app to avoid harm as much as possible, our app was designed to be as hands free as possible so the user could set the app to record or ride a trail and then start their ride, from there no user intervention is necessary until their ride is over with. We also designed the user interface much like the dashboard of a car so the user can gain information at a glance as not to distract the user from safe riding principals. 
  
### Respect privacy.
Our app respects the privacy of the individuals by not recording any of the given login information from google, our app and database only stores only a unique user id even if the database becomes compromised no personal data will be lossed 
 
### Honor confidentiality.
Our app also honors confidentiality when interacting with trails recorded by other users, no names dates or time of day will be given about the user to other users and when they were at a location
 
### Strive to achieve high quality in both the processes and products of professional work.
Our goal was to provide a high quality app at each stage of development so that it was always in a state to be usable. In the end we wanted a fully functional app that was nearly bug free and ready to be published to the Google Play Store along with a product that looked professional so that people would actually want to download and use our app.
 
 
### Maintain high standards of professional competence, conduct, and ethical practice.
Throughout development we stressed the importance of professional conduct and ethical practices. If we set a time for a meeting we would always be on time and always give a reasonable amount of notice beforehand. We also made sure that all of our work was done ethically. 
 
### Accept and provide appropriate professional review.
During our applications development we would always try to review each other's work in a professional manner in order to ensure that we were able to achieve our quality standards.
 
### Design and implement systems that are robustly and usably secure.
Our app implements a firebase database in conjunction with google logins arguable some of the most secure software provided by Google, Google is known to be one of the most advanced software companies providing the most uptodate, well kept, and secure code.
 
### Uphold, promote, and respect the principles of the Code.
Our team strived to keep our code clean and readable using profesional naming conventions along with in depth code comments, and code formatting practices.


## Teamwork Reflection
 We had group meetings in person on a weekly basis in order to facilitate steady application development. We would use these meeting times in order to divide work, figure out major problems, and work on sprint reports. Along with our frequent meetings we also communicated frequently on slack in order to express ideas and solve smaller issues. At the beginning of the project we decided to split up the work between each team member into broad sections. Patton worked mostly with the Firebase Database, Sam did a lot of work with the map and GPS locations, and Braedin worked with the UI of the application. Overall, we believe that this project has improved our ability to work as a team because we had to manage every aspect of the project ourselves.

## Conclusion  

Over the course of this project we learned how to build a cross platform mobile application with Flutter along with the language Dart and faced a hand full of challenges. Using Flutter and Dart we were able to complete a cross platform application for crowdsourced bike trails. Along the way we encountered issues with Flutter compatibility because it was still in beta. Our application was unable to build due to incompatibility between certain Flutter versions and plugin versions. After some troubleshooting we were able to solve the issue and continue building our application. 

One thing that we wish we had done differently was the map integration so that we could have some sort of overlay built into the same screen. Unfortunately, the ability to do this was not available until close to the end of the development of the application. However, this would be a good feature to implement in the future. Looking forward we plan to attempt to maintain the application and bugs thats users find while using our app. We already have some ideas to implement such as keeping the application recording trails while the users phone is locked and using geolocating or something similar to differentiate what trails to load when a user launches the app based off their relative location.

Some of the keys to our projects success was the frequency of our meetings, our communication, and flexibility with our schedules. We had weekly meetings in person along side weekly meetings in voice chats to help each other alongside make sure the project is what we envisioned. Also throughout the project we were in constant contact using slack for small questions and troubleshooting. We also made sure to finish tasks that hindered the work of another team members in a timely manner. One thing we wish we would have done differently would be deeper research into how a flutter application was built. From how flutter handles widgets, such as our navigation bar, compared to activities. Having a better understanding of how it all fit together would have prevented us from needing to restructure our code halfway through the project. Overall, we our happy with the final version of our project and believe that the application is fully functional and to our knowledge bug free.


