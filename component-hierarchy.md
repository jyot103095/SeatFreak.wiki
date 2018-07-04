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
* `TicketsContainer` + `MapContainer`
  * Components:
    * `ticketItem`
      * State: `tickets[:id]`, `seats[:id]`
    * `map`
      * State: `venues[:id]`

## Tracker
* `TrackerContainer`
  * Components:
    * `trackerTabs` + `trackedItemsContainer`
      * State: `users[:id]`, `artists[:id]`/`events[:id]`/`teams[:id]`/`venues[:id]`

## Session
* `ContentContainer` + `SessionFormContainer`
  * State: `errors.login`