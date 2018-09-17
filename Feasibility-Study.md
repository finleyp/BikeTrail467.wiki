# Team Bike Trails

### Braedin H.  Patton F.  Sam C. :

## Overview

We are building a cross platform mobile application that will track information about bike trails. The trail data will be crowdsourced, allowing users to track trails as they ride and enter miscellaneous information about the trail. The app will also allow users to rate trails. Along with tracking trails, the application will feature a dashboard that gives certain stats about a user’s bike ride such as instantaneous speed, average speed, miles ridden, and approximate calories burned.

## Languages

The app will be written in Dart using Android Studio with the Dart and Flutter plugins. Flutter is an open source sdk created by google and allows the programmer to write apps for both Andriod and IOS devices by utilizing the dart language. We will also be creating our database using MySQL.

## Frameworks, Libraries, and APIs

In order to display maps on both IOS and Android we will be using a Flutter plugin developed by AppTreeSoftware called map_view. The map_view plugin provides us with the necessary functionality from the Google Maps SDK for both IOS and Android, making it easier to maintain/upgrade the map functionality by only having a single codebase written in Dart. In order to take more frequent location updates we will also be using the map_native plugin developed by Mahdi K. Fard. We have chosen to use Amazon RDS in order to host our database. The application will use HTTP query based requests in order to communicate with our database.

## Code Repository Organization

The repository for Bike Trails applications code will be held on a GitHub repository.  There will be a master branch holding the current version of our phone application. Then each member on the team has their own branch separate from the master branch hosted. Before any team member is allowed to push or merge to the master branch from their branch we will meet and agree that it should be pushed or merged. This will allow us to work on seperate parts of the app without having to worry about accidently putting bad code in the place of our main code.

## Preliminary Database Structure

The current structure of the database for our Bike Trails application will be a two table system. The main table will host a list of trails with information about it, such as seen in figure one. The second table will hold the GPS coordinates of the trails. The UI will load bike trails based off the users gps location and then when the user selects a bike trail an internal query will run and find the bike trail on the second table and download the coordinates  to local memory.

[[screenshots/database.png]]

## System Organization

When a user opens the app public trails in their area will load into the map from the AWS database. Once they track a trail, all the trail data will be stored locally on the phone. Users will also have the option to share their trails publicly, at this point the trail data would be uploaded to the AWS server.

[[screenshots/sketch.png]]

## Development

The development of the mobile application will be done in Android Studio using the Flutter and Dart extensions. The application will be written in the Dart language. The main file will have two sections one that will host all the classes and functions written for the Bike Trail mobile app. This  code will be what draws polylines to the map, saves and loads trails into local storage and the rest of the back end of the app. The other part of the main file will be a widget class. The widget class is the front end of the app and will determine what the user will see and be able to interact with.

## Non-Trivial Requirement

### Map

The main requirement of this application is going to be a map UI that shows the routes of all the trails in the area along with tracking trails during a bike ride. In order to track trails we will be periodically taking the gps coordinates of the user’s phone and drawing a trail along these points. We will use an algorithm of our own design in order to control how often we pull the user’s gps location based on the speed they are moving. This will allow us to make more detailed lines on the map when a user is moving at higher speeds, but also not pull too many points when a user is moving slowly.

[[screenshots/map1.png]] [[screenshots/map2.png]]


## Storyboards

The application will be made up of three main activities. The initial activity will be a dashboard that will show the current speed along with other useful statistics. There will be two buttons that navigate to the map and saved trails.


[[screenshots/storyboard.png]]

### Map Activity

The following two pictures are examples of routes that would be displayed to a user when they open the map activity. 

## Division of Labor

The division of labor will be assigned based off the sprint we are in. This is to ensure that we still communicate and the project design of a particular aspect is within the bounds of the project goals. For the first Sprint the division of labor will be split up with Braedin will take lead on the User Interface. Braedin has an interest in working with the front end of the app. Patton will take lead on saving files locally and loading them into the map. He is interested in working with the local memory on the device and working with the map view and display. Sam will take lead on the map functionality such as drawing polylines and real time updates while creating a trail. He is interested in working with the map_view plug in. Each member still expects to have a hand in the entire app and will be helping the others achieve their goals. For Sprints two and three roles have not been assigned yet and will be when we are closer to the Sprints.

## Deliverables and Milestones

### Sprint 1

Working map, in offline mode (database detached)   
Savable map object/file to open different trails 
Record new trails object/file
Load recorded trails object/file 
Base User Interface 
Start of dashboard
Simple list of trails to open plotted trails


### Sprint 2
**Sprint 2 project goals may change based off of Sprint one accomplishments**  
Updated and expand User Interface  
Update GPS pulls to increase accuracy of gps coordinates  
Include algorithm to refine GPS pull times to increase frequency as current speed increases   
Database Implementation 


### Sprint 3
**Sprint 3 project goals may change based off of Sprint’s one and two accomplishments**  
Finalize User Interface  
Button overlay displayed over map  
Crowd Sharing trails system  

