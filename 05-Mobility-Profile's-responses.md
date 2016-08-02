# Mobility Profile's reponses

This is developer documentation about responses Mobility Profile sends to your journey planner and how they differ.

## Initializing the message listener

You need to call setMessageListener(MessageListener listener) from your activity's onCreate() method. You can create your own class that implements the MessageListener or extends AbstractMessageListener and override only some of the methods.

## Connection events

**`onConnect()`**

This method is called when we get connected to Mobility Profile. After this method is called you can start sending requests to Mobility Profile.

***

**`onDisconnect`**

This method is called when we get disconnected from Mobility Profile. If this is called when your journey planner is running, it probably means Mobility Profile's process was killed.

## Response events

These methods are called regardless of whether you requested inter city or intra city suggestions.

***

**`onSuggestionsResponse(List<String> suggestions)`**

This method is called when Mobility Profile responds to our request and sends us a list of suggestions. The list will always contain at least one valid suggestions. If there were no valid suggestions available, onNoSuggestions() is called instead. Both this one and the method below will always be called at the same time.

***

**`onSuggestionsResponse(String suggestion)`**

Like above, but instead of a list, this method gives just the first suggestion. If there were no valid suggestions available, onNoSuggestions() is called instead. Both this one and the method above will always be called at the same time.

***

**`onNoSuggestions()`**

This method is called when Mobility Profile got our request but didn't have any valid suggestions available. If this method is called, neither one of onSuggestionsResponse-methods will be called.

***

**`onUnknownRequest`**

This method is called when we send an unknown code to Mobility Profile. This basically means the user is using an incompatible version of Mobility Profile that doesn't support the request we made. You can suggest the user to update their Mobility Profile or just ignore this completely.

***

**`onUnknownResponse`**

This method is called when Mobility Profile sends us an unknown code. This means your journey planner doesn't support the latest version of Mobility Profile or the user hasn't updated to the latest version.