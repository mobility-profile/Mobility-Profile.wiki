
A quick guide for help getting familiar with the strucure of Mobility Profile. 
The contents of the packages are explained and the most important classes mentioned.

**MainActivity** in root package is run when the application is lauched.


### Package 'data'
Contains classes for saving and inserting location data to/from the database.


### Package 'domain'
Contains classes for creating location data objects, including

- _CalendarTag_ (key-value pairs used for converting calendar event locations to actual addresses)
- _Coordinate_ (location coordinates)
- _GpsPoint_ (location points when tracking the user's movements)
- _InterCitySearch_ (route searches the user has made between cities)
- _Place_ (locations the user has visited, clusterized from _GpsPoints_)
- _RouteSearch_ (route searches the user has made within cities)
- _StartLocation_ (starting locations created when creating suggestions)
- _TransportMode_ (transport modes)
- _Visit_ (visiting times to _Places)_


### Package 'remoteconnection'
Contains classes for inter-app communication.

**RequestHandler**
Used for processing incoming messages from other applications.


### Package 'suggestions'
Contains classes for calculating destination suggestions.

**Suggestion**
A class for creating _Suggestion_ objects that are sent to other applications.

**DestinationLogic**
Collects and creates lists of destination suggestions from all the _SuggestionSources_. 

**SuggestionSource**
An interface for all suggestion types.


### Package 'suggestions/sources'
Contains classes for calculating suggestions from different sources. All classes implement _SuggestionSource_.


### Package 'suggestions/locationHistory'
Contains classes for clustering _GpsPoints_ and creating _Places_ from clusters.


### Package 'ui'
Contains classes for creating the user interface of Mobility Profile.


### Package 'util'
Contains classes for miscellaneous tasks.