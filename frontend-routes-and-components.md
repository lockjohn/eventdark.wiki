
Our components are organized as follows:

* `Root`
* * `App`
* * * `NavBar`
* * *  main components render here
* * * `Footer`

The following routes, defined in App, will render as main components:

* `/`
* * `Splash`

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
* `/u/:userId/myprofile`
* * `OrganizerProfileForm`
* `/u/:userId/myevents`
* * `OrganizerManageEvents`
* `/location/events`
* * `LocationEvents`

`ChirpIndex`
`ChirpIndexItem`
`/chirps/new`
`ChirpForm`
`/chirps/:chirpId`
`ChirpShow`
`/chirps/:chirpId/edit`
`ChirpForm`