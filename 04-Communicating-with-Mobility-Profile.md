# Commumnicating with Mobility Profile

This is developer documentation about all the messages you can send to Mobility Profile. All these methods can be called from mobilityProfile-object that is inherited from MobilityProfileApp.

## Requets

**`requestIntraCitySuggestions()`**

This method can be used to request Mobility Profile a list of route suggestions when moving inside a city or a metropolis. This is what most journey planner apps want to use 99% of the time.

***

**`requestInterCitySuggestions()`**

Similar to requestIntraCitySuggestions, but instead of giving suggestions inside a city, this method gives better suggestions when moving between cities. Journey planner apps that are made specifically for inter city travelling should use this method.

## Info messages

**`sendSearchedRoute(String startLocation, String destination)`**

This method should be called every time the user makes a route search. This sends Mobility Profile information about the search so that it can improve future suggestions.

