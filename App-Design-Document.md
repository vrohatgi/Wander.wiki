## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
Wander recommends nearby locations that are fun to visit with friends and family to promote spending time outdoors and enjoying nature. Instead of suggesting places like restaurants and shops, Wander will recommend hiking trails and nearby parks/beaches. Anyone can log in, put in their current location, and be provided with a list of locations. 

If I have time, Wander will also allow users can input how much time they have to spend on an activity, and Wander suggests activities that are perfectly tailored to that given amount of time. Users can also add friends on Wander and schedule group activities by voting. 

The experiences and memories that Wander helps create are invaluable.

#### Audience 
This app is meant for busy professionals, teenagers, and anyone who feels like they aren't getting enough fun in the sun.

#### Experience
- A normal user would occasionally search for locations to visit. 
- A power user would use the app more frequently and invite friends to vote on different locations.

[Back to top ^](#)

---

### Technical

#### Screens
- The first screen will look similar to the first screen of Yelp. There will be a search bar on the top, buttons that suggest places to go (categories like Hiking, Swimming Pools, etc. that can be implemented with Apple MapKit). At the bottom of the screen, there will be an option to view the most popular places. 
- In the search bar on the first screen, users can filter their searches by typing in their current location and a category (e.g. Swimming Pools). However, they do not have to put in a category. If they choose to leave the category section blank, Wander will display a single list of all outdoor locations combined. The locations will be ordered by distance (closest locations will be toward the top of the list, while locations that are further away will be toward the bottom of the list).
- Users can click on any of the locations in the list. They will be directed to a screen with more information about the location (including Yelp reviews) and a Maps views of how to get there. 

If I have time:
- The first main screen will be the login page. It has the traditional username, password, and sign up bars, as well as the "Forgot your password?" option. 
- A new user will be directed to a screen that allows them to input all of their information. 
- When the user clicks on one of the places to visit, a page with reviews of the location will show up. The first button on the page will direct the user to a map with the suggested route to get to the final destination. The second button will be for inviting friends. When a user adds friends to a location he/she has selected, friends can input whether they will be going to the destination as well, or suggest a different location. When multiple locations are suggested, an option to vote will be given.

#### External services
* [list which APIs or external services will your app use?] Apple Maps API (MapKit), Trail API, Yelp API (to implement Yelp reviews if there are any)

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need] 
* View Controllers
  * [list all view controllers you will need] 
* Other Classes
  * [list any other classes you will need] 

#### Data models
* [list all Parse data models your app will need] Obtain data from Apple Maps, store user data

If I have time: Firebase

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
- should be finishing a usable app
- make main screens (list of locations, etc.) [2 days]
- input Apple Maps API [1 day]
- input Trail API [2 days]

#### Week 2
_finishing a usable build_
- should be finishing all core features
- start working on app logic 
- input Google Maps API 

#### Week 3
_starting the polish_
- ensure UI is simplistic/clean

#### Week 4
_submitting to the App Store_
- should be finishing the polish -- demo day on Saturday! 
- make sure there aren’t any major bugs
- user testing [3 hours]
- launching the app (setting up developer account and iTunes account, then uploading to iTunes account) [8-12 hours] 


[Back to top ^](#)
