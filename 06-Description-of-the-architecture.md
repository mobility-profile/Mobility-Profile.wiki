
A quick guide for help getting familiar with the strucure of Mobility Profile. 
The contents of the packages are explained and the most important classes mentioned.

**MainActivity** in root package is run when the application is lauched.

<br>
## Package 'data'
Contains classes for saving and inserting location data to/from the database.

<br>
## Package 'domain'
Contains classes for creating location data objects, including

- _CalendarTag_ (key-value pairs used for converting calendar event locations to actual addresses)
- _Coordinate_ (location coordinates)
- _GpsPoint_ (location points created when tracking the user's movements)
- _InterCitySearch_ (route searches the user has made between cities)
- _Place_ (locations the user has visited, clusterized from _GpsPoints_)
- _RouteSearch_ (route searches the user has made within cities)
- _StartLocation_ (starting locations created when creating suggestions)
- _TransportMode_ (transport modes)
- _Visit_ (visiting times to _Places)_

<br>
## Package 'remoteconnection'
Contains classes for inter-app communication.

**RequestHandler**<br>
Used for processing incoming messages from other applications.

<br>
## Package 'suggestions'
Contains classes for calculating destination suggestions.

**Suggestion**<br>
A class for creating _Suggestion_ objects that are sent to other applications.

**DestinationLogic**<br>
Collects and creates lists of destination suggestions from all the _SuggestionSources_. 

**SuggestionSource**<br>
An interface for all suggestion types.

<br>
## Package 'suggestions/sources'
Contains classes for calculating suggestions from different sources. All classes implement _SuggestionSource_.

<br>
## Package 'suggestions/locationHistory'
Contains classes for clustering _GpsPoints_ and creating _Places_ from clusters.

<br>
## Package 'ui'
Contains classes for creating the user interface of Mobility Profile.

<br>
## Package 'util'
Contains classes for miscellaneous tasks.