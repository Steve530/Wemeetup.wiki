## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/related-group`
  + `GroupIndex`
    + `GroupIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `GroupIndex`
    + `GroupIndexItem`
+ `/events/new`
  + `EventForm`
+ `/events/:eventId`
  + `GroupShow`
+ `/events/:eventId/edit`
  + `GroupForm`