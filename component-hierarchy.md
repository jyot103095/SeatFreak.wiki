## Functional Component Hierarchy
* `Root`
  * `App`
    * `Header`
    * `Main Page`
    * `Footer`

## Header
* **Components**
  * Navbar Container
    * SeatFreak logo
    * Navigation links
    * Session buttons
* State: `session`
## Main Page
* State: `events`
* **Components**
  * `EventItem`
    * State: `events[:id]`, `artists[:id]`/`venues[:id]`/`teams[:id]`