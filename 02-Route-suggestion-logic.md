# Route suggestion logic

The app uses calendars, previously searched routes by the user, and places where the user has visited, to predict where the user is going.


## Calendar

MobilityProfile checks if there are any events taking place within the next three hours from all calendars on the user's device. It returns only events where the location field is not empty.


## Routes

MobilityProfile saves previously searched routes to the database. It can search for trips that have the current location as starting point, and suggest destinations based on previously used routes. It can also take current time in consideration and suggest locations that have been set as destinations at around the same time in the past.


## Visits

MobilityProfile can track the user and suggest destinations based on previous visits to locations.

MobilityProfile clusters GPS data to find locations the user visits frequently. Destinations can be suggested based on where the user has gone in similar circumstances in the past, including current location and two previous locations.

## Favourites

Users can add their favourite places to MobilityProfile and receive destination suggestions based on them. MobilityProfile also suggests frequently visited places (based on tracking) which can be favourited by the user. These suggestions show up in the favourites list in the MobilityProfile app.