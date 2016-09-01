# Mobility Profile API

This documentation is for developers. Here you can find instructions on how to integrate Mobility Profile to your journey planner application.

[Repository for Mobility Profile API.](https://github.com/ZMaster13/Mobility-Profile-API)

## Overview

Mobility Profile is a background process that your journey planner application connects to. You can technically write your own code for communicating with Mobility Profile, but [Mobility Profile API](https://github.com/ZMaster13/Mobility-Profile-API) provides a much easier and simpler way for doing so.

When the user opens a journey planner that is integrated to Mobility Profile, it immediately starts connecting to it. Once connected, the journey planner can start sending suggestion requests to Mobility Profile, which calculates the best suggestions and sends them back to the journey planner. Those suggestions can then be filled in automatically in the search box or suggested to the user in some other way. When the user has searched for a trip, information about it will be sent to Mobility Profile so that it can then improve further suggestions.

## Permissions

Using Mobility Profile requires the user to give your journey planner a permission to access Mobility Profile's data. To request the permission, add the following line to your application's AndroidManifest:
```xml
<uses-permission android:name="fi.ohtu.permission.MOBILITY_PROFILE" />
```

Note that if you are targeting API level 23 or higher you also need to [request the permission at run time](https://developer.android.com/training/permissions/requesting.html).

## Getting Started

First, download the latest mobility-profile-api.jar from the [repository](https://github.com/ZMaster13/Mobility-Profile-API/releases) and add it to your application as a library module.

Here is a simple example how you can then use it in your application:

```java
// Your Activity should extend MobilityProfileApp
public class ExampleActivity extends MobilityProfileApp {
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // This method should be called before making any requests or sending any information to
        // Mobility Profile. Otherwise the application will crash.
        mobilityProfileInterface.setMode(MobilityProfileInterface.MODE_INTRACITY);

        // This method should be called on your activity's onCreate() method before making any
        // requests to the Mobility Profile. You can use AbstractMessageListener to handle some
        // of the events or make your own class that implements the MessageListener.
        setMessageListener(new AbstractMessageListener() {
            @Override
            public void onConnect() {
                // We got connected to Mobility Profile, just request a list of suggested
                // destinations.
                mobilityProfileInterface.requestSuggestions();
            }

            @Override
            public void onSuggestionsResponse(String suggestions) {
                // Mobility Profile responded to our request and sent a string of the most probable
                // next destinations in GeoJSON form in JSONArray. Suggest destinations to the user
                // in a pop up list or in some other way.

                // Note that onSuggestionsResponse(List<Place> suggestions) will be called as
                // well in case you don't want to handle JSON strings.

                // If this method is called, there is always at least one suggestion in the list.
                // If Mobility Profile didn't have any relevant suggestions, onNoSuggestions() is
                // called instead.
            }
        });
    }

    public void searchTrip() {
        // Some journey planner application logic.
        // ...

        // When the user has searched for a trip, we should send information about it to
        // MobilityProfile so future suggestions can be more accurate.
        mobilityProfileInterface.sendSearchedRoute(new Place(20.00f, 30.00f), new Place(40.00f, 54.00f));
    }
}
```

There are a few important things to note:
* Activity needs to extends MobilityProfileApp.
* setMode and setMessageListener should be called from the activity's onCreate() method.
* Requests to Mobility Profile can be called from the mobilityProfileInterface object that is inherited from MobilityProfileApp.
* When the user has searched for a trip, you should send information about it to Mobility Profile so future suggestions can be more accurate (even if the trip was what Mobility Profile originally suggested). Use `mobilityProfileInterface.sendSearchedRoute(startLocation, destination)` for that.
* You can create multiple activities that all extends MobilityProfileApp.