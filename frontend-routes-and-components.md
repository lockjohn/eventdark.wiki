
Routes & Components Structure:

* `Root`
* * `App`
* * * `NavBar`
* * * * `EventSearchBar`
* * *  main components render here
* * * `Footer`

The following routes, defined in App, will render as main components:

* `/`
* * `Splash`
* * * `EventSearchBar`
* * * `EventLocationPopularIndex`
* * * * `EventLocationPopularIndexItem`- multiple
* * * `TopCategoryImageIndex`

* `/signin`
* * `SessionForm` 'enter email':
* * * `/signin/login`
* * * * `SignInForm`
* * * `/signin/signup`
* * * * `SignUpForm`
* * * `/organizer/signup`
* * * * `OrganizerPackageForm`
* * * * `CreateEventForm`

* `/u/:userId`
* * `UserShowPage`
* * `BookmarksIndex`
* * * `BookmarksIndexItem`
* * `RegistrationsIndex`
* * * `RegistrationsIndexItem`
* * `FollowingIndex`
* * * `FollowingIndexItem`

* `/u/:userId/myprofile`
* * `OrganizerProfileForm`
* `/u/:userId/myevents`
* * `OrganizerManageEvents`

* `/location/events`
* * `LocationEvents`
* * * `CategoryIconIndex`
* `/location/events/:eventId`
* * `EventShowPage`
* * * `OrganizerDescription`
* * * `EventCategoryLocationSimilarIndex`
* * * * `EventCategoryLocationSimilarIndexItem`
* * * `EventTagsIndex`
* * * * `EventTagsIndexItem`
