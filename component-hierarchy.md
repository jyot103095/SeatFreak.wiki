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
    * Components
      * `EventsList`
        * State: `events`, `artists[:id]`/`venues[:id]`/`teams[:id]`

## Event Tickets
* `TicketsIndexContainer` + `VenueMapContainer`
  * Components:
    * `TicketIndexItem`
      * State: `tickets`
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