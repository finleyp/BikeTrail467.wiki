# Team Bike Trails

### Braedin H.  Patton F.  Sam C. :

## Overview

We are building a cross platform mobile application that will track information about bike trails. The trail data will be crowdsourced, allowing users to track trails as they ride and enter miscellaneous information about the trail. The app will also allow users to rate trails. Along with tracking trails, the application will feature a dashboard that gives certain stats about a user’s bike ride such as instantaneous speed, average speed, miles ridden, and approximate calories burned.


## Languages

The app will be written in Dart using Android Studio with the Dart and Flutter plugins. 

## Frameworks, Libraries, and APIs

In order to display maps on both IOS and Android we will be using a Flutter plugin developed by AppTreeSoftware called map_view. The map_view plugin provides us with the necessary functionality from the Google Maps SDK for both IOS and Android, making it easier to maintain/upgrade the map functionality by only having a single codebase written in Dart. We have chosen to use Amazon RDS in order to host our database. The application will use HTTP query based requests in order to communicate with our database.

## Code Repository Organization

The repository for Bike Trails code will be held on a GitHub repository.  There will be a master branch holding the current version of our phone application. Then each member on the team has their own branch separate from the master branch hosted. Before any team member is allowed to push or merge to the master branch from their branch we will meet and agree that it should be pushed or merged. This will allow us to work on seperate parts of the app without having to worry about accidently putting bad code in the place of our main code.


## Preliminary Database Structure

The current structure of the database for our bike trails application will be a two table system. The main table will host a list of trails with information about it, such as seen in figure one. The second table will hold the GPS coordinates of the trails. The UI will load bike trails based off the users gps location and then when the user selects a bike trail an internal query will run and find the bike trail on the second table and download the coordinates  to local memory.

## System Organization

When a user opens the app public trails in their area will load into the map from the AWS database. Once they track a trail, all the trail data will be stored locally on the phone. Users will also have the option to share their trails publicly, at this point the trail data would be uploaded to the AWS server.




## Development

## non-trivial requirement
For every non-trivial requirement, indicate at least one possible solution. This could be a brute-force algorithm that you’ve found, or the outline of one you’ve developed yourself.
## wireframes or storyboards
Idk if we need one this is for non trivial ui

## Division of Labor
Describe why the work is being assigned to that particular person(s). Do they have special knowledge in that area? Do they have a keen interest in that topic? 
## Deliverables and Milestones

### Sprint 1
Working map, in offline mode (database detached) 
Base User Interface 
### Sprint 2
Updated UI add in things like speed

### Sprint 3
Crowd Sharing trails system?
Database Implementation 



