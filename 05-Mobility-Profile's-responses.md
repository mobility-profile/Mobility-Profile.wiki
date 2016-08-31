# Mobility Profile's responses

This is developer documentation about responses Mobility Profile sends to your journey planner.

## Initializing

You need to call setMessageListener(MessageListener listener) from your activity's onCreate() method. You can create your own class that implements the MessageListener or extends AbstractMessageListener and override only some of the methods.

You also need to call mobilityProfileInterface.setMode(int mode) from onCreate(). This changes the way route suggestions work. Currently available modes are intracity and intercity. Intracity mode should be used if your application provides route suggestions mainly inside a city or a metropolis. Intercity mode should be used for suggestions between cities.

## Connection events

**`onConnect()`**

This method is called when we get connected to Mobility Profile. After this method is called you can start sending requests to Mobility Profile.

***

**`onDisconnect()`**

This method is called when we get disconnected from Mobility Profile. If this is called when your journey planner is running, it probably means Mobility Profile's process was killed.

## Response events

These methods are called regardless of whether your application mode is set to intracity or intercity.

***

**`onSuggestionsResponse(String suggestions)`**

This method is called when Mobility Profile responds to our request and sends us a list of suggestions. Suggestions are given as a JsonArray. The JsonArray will always contain at least one valid suggestion. If there were no suggestions available, onNoSuggestions() is called instead. Note that this method and the method below will always be called at the same time, so you can choose which one you want to use.

***

**`onSuggestionsResponse(List<Suggestion> suggestions)`**

Same as the method above, but instead of a JsonArray, this method gives suggestions as a list of suggestion objects. If there were no suggestions available, onNoSuggestions() is called instead. Note that this method and the method above will always be called at the same time, so you can choose which one you want to use.

***

**`onNoSuggestions()`**

This method is called when Mobility Profile got our request but didn't have any valid suggestions available. If this method is called, neither one of onSuggestionsResponse methods will be called.

***

**`onTransportPreferencesResponse(String preferences)`**

This method is called when Mobility Profile sends us a list of transport mode preferences.

***

**`onUnknownRequest()`**

This method is called when we send an unknown code to Mobility Profile. This basically means the user is using an incompatible version of Mobility Profile that doesn't support the request we made. You can suggest the user to update their Mobility Profile or just ignore this completely.

***

**`onUnknownResponse()`**

This method is called when Mobility Profile sends us an unknown code. This means your journey planner doesn't support the latest version of Mobility Profile or the user hasn't updated to the latest version.