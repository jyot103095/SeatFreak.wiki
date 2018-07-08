## Functional Component Hierarchy
* `Root`
  * `App`
    * `Header`
    * `Main Page`
    * `Footer`

## Header
* `Navbar`
  * Components:
    * `SessionButtonsContainer` + `SessionButtons`
    * State: `session`

## Main Page
* `ContentContainer`
  * State: `events`
    * Components
      * `EventsList`
      * State: `events[:id]`, `artists[:id]`/`venues[:id]`/`teams[:id]`

## Event Tickets
* `TicketsIndexContainer` + `VenueMapContainer`
  * Components:
    * `TicketIndexItem`
      * State: `tickets[:id]`
    * `VenueMap`
      * State: `venues[:id]`

## Profile
* `TabsContainer`
  * Components:
    * `TrackedItemsContainer`
      * State: `current_user[:id]`, `performers`/`events`/`venues`
    * `UserTicketsContainer`
      * State: `current_user[:id]`, `tickets`
    * `UserUpdateFormContainer
      * State: `current_user[:id]`

## Session
* `SessionFormContainer`
  * State: `errors.login`