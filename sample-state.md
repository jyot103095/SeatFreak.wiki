```
{ 
  entities:
  {
    currentUser: {
      "13": {
        id: 13,
        username: 'jyotboat',
        trackedEventIds: [23],
        trackedTeamIds: [25],
        trackedPerformerIds: [6]
      }
    },
    events: {
      "23": { 
        id: 23,
        venueId: 2,
        date: 09/15/2018,
        time: 08:00 P.M.,
        performerId: 6,
        cheapestTicketId: 125
      },
      "8": {
        id: 8,
        venueId: 5,
        date: 09/15/2018,
        time: 08:00 P.M.,
        teamIds: [25, 32],
        cheapestTicketId: 53
      }
    },
    venues: {
      "2": {
        id: 2,
        name: 'Wells Fargo Center',
        city: 'Philadelphia'
      },
      "5": {
        id: 5,
        name: 'Madison Square Garden',
        city: 'East Rutherford'
      }
    },
    performers: {
      "6": {
        id: 6,
        name: 'Migos',
        imageUrl: 'some-url-where-this-image-will-be-stored.png'
      }
    },
    teams: {
      "25": {
        id: 25,
        name: 'Oklahoma City Thunder'
      },
      "32": {
        id: 32,
        name: 'New York Knicks'
      }
    },
    tickets: {
      "125": {
        id: 125,
        price: 85
      },
      "53": {
        id: 53,
        price: 50
      }
    }
  },
  errors: {
    login: ['Invalid username/password']
  }
  session: {
    currentUser: 13
  }
}
```