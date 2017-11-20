# Component Hierarchy

## Functional Component Hierarchy
+ `Root`
    - `App`
        * `NavBar`
        * `MainPage`
        * `Footer`
## NavBar
+ `NavBar`
    - Components:
        * `SessionsContainer`
            * State: `session`
## Main Page
### Session
+ `SessionFormContainer` + `SessionForm`
    - Route: `/#/login` and `/#/signup`
    - State: `errors`, `ui`
### Events
+ `EventCardList` + `EventCardListContainer`
    - Route: `/`
    - State: `events`
    - Components:
        * `EventCardListItem`
            * State: `event[:id]`, `ui`, `currentUser: {likes: [:ids] }`
### Event Details
+ `EventDetail`
    - Route: `/#/event/:id`
    * State: `event[:id], `ui`, `currentUser`
### RecentlyViewedListContainer
+ Route: `/`
+ State: `recentlyViewedEvents: [ event[:ids] ]`
+ Components:
    * `RecentViewedEventCard`
### DifferentLocationCardList
+ Route: `/`
+ Components:
    - `LondonCardItem`, `NewYorkCardItem`, `LosAngelesCardItem`, `SanFranciscoCardItem`
        * Route: `/#/location/:city`
        * State: `events`
## Footer
+ Route: `/`
+ Components:
    - `AppInfo`, `SocialMediaList`, `MenuList`, `AboutList`, `FanHubList`
    
        

