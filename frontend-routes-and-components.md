
Routes & Components Structure:

* `Root`
  * `App`
    * `NavBar`
    *  main components render here
    * `Footer`

The following routes, defined in App, will render as main components:

* `/`

* `Splash`
     * `EventSearchBar`
     * `EventLocationPopularIndex`
     * `EventLocationPopularIndexItem`- multiple
     * `TopCategoryImageIndex`

* `/signin`
  * `SessionForm` 'enter email':
* `/signin/login`
  * `SignInForm`
* `/signin/signup`
  * `SignUpForm` 
* `/organizer/signup`
  * `CreateEventForm`

* `/events/tickets`
  * `UserShowPage`
  * `RegistrationsIndex`
    * `RegistrationsIndexItem`

* `/events/:eventId`
  * `EventShowPage`
  * `RegisterModal`
  * `EventCategoriesIndex`
    * `EventTagsIndexItem`

* `/events/new`
  * `CreateEventForm`

* `/events/:eventId/edit`
  * `EventEditPage`

* `/e/:category`
  * `CategoryIndexPage`

* `/search/:search-params`
  * `SearchShowPage`