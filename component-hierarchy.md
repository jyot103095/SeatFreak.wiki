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
      * `EventItem`
      * State: `events[:id]`, `artists[:id]`/`venues[:id]`/`teams[:id]`

## Event Tickets
* `TicketsContainer` + `VenueMapContainer`
  * Components:
    * `TicketItem`
      * State: `tickets[:id]`, `seats[:id]`
    * `VenueMap`
      * State: `venues[:id]`

## Tracker
* `TrackerContainer`
  * Components:
    * `TrackerTabs` + `TrackedItemsContainer`
      * State: `users[:id]`, `artists[:id]`/`events[:id]`/`teams[:id]`/`venues[:id]`

## Session
* `SessionFormContainer`
  * State: `errors.login`