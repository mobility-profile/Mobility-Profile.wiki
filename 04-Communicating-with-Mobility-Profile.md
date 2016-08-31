# Communicating with Mobility Profile

This is developer documentation about all the messages you can send to Mobility Profile. All these methods can be called from mobilityProfile object that is inherited from MobilityProfileApp.

***

**`requestSuggestions()`**

This method can be used to request Mobility Profile a list of route suggestions. Whether the suggestions are for intracity or intercity travelling depends on the mode you have set the application to.

***

**`requestTransportModePreferences()`**

This method can be used to request Mobility Profile a list of transport mode preferences the user has set.

***

**`sendSearchedRoute(Place startLocation, Place destination)`**

This method should be called every time the user makes a route search. This sends Mobility Profile information about the search so that it can improve future suggestions.

