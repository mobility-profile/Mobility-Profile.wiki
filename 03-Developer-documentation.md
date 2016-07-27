# The Mobility Profile API

This is documentation for developers. Here you can find instructions on how to integrate Mobility Profile to your navigation application.  
[Repository for the Mobility Profile API.](https://github.com/ZMaster13/Mobility-Profile-API)

## Usage

You can use the Mobility Profile API to transmit messages between your application and Mobility Profile. The API receives route suggestions from Mobility Profile and sends back destinations the user accepted or typed in to make further suggestions more accurate. 

The Mobility Profile API works in the following way:  
> The user opens a navigation application. The application calls the Mobility Profile API to make a request to Mobility Profile for a most likely destination. Mobility Profile calculates the destination and sends it back to the API. The navigation application can then retrieve the destination from the Mobility Profile API and fill it in the search box.  

> Once the user has either accepted the destination or typed in a different one, it is send to Mobility Profile via the Mobility Profile API.

## Permissions

Using Mobility Profile requires the user to give your Journey Planner a permission to access Mobility Profile's data. To request the permission, add the following line to your application's AndroidManifest:
```xml
<uses-permission android:name="fi.ohtu.permission.MOBILITY_PROFILE" />
```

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

        // This method should be called on your activity's onCreate() method before making any
        // requests to the Mobility Profile. You can use AbstractMessageListener to handle the
        // events or make your own class that implements the MessageListener.
        setMessageListener(new AbstractMessageListener() {
            @Override
            public void onConnect() {
                // We got connected to the Mobility Profile, just request the most likely next
                // destination.
                mobilityProfile.requestMostLikelyDestination();
            }

            @Override
            public void onGetMostLikelyDestination(String destination) {
                // Mobility Profile responded to our request and sent the most probable next
                // destination. Just put the destination to your journey planner's destination
                // field or suggest it to the user in some other way.
            }

            @Override
            public void onGetListOfMostLikelyDestinations(ArrayList<String> destinations) {
                // Mobility Profile responded to our request and sent a list of the most probable next
                // destinations. Suggest destinations to the user in a pop up list or in some other way.
            }

            // There are more methods for handling the events, check MessageListener's javadoc for
            // more information.
        });
    }

    public void searchTrip() {
        // Some journey planner application logic.
        // ...

        // When the user has searched for a trip, we should send information about it to the
        // MobilityProfile so future suggestions can be more accurate.
        mobilityProfile.sendSearchedRoute("Start location", "Used destination");
    }
}
```

There are few important things to note:
* Activity needs to extends MobilityProfileApp.
* setMessageListener should be called from the activity's onCreate() method.
* Requests to the Mobility Profile can be called from the mobilityProfile object that is inherited from the MobilityProfileApp.
* When the user has searched for a trip, you should send information about it to the Mobility Profile so future suggestions can be more accurate (even if the trip was what Mobility Profile originally suggested). Use `mobilityProfile.sendSearchedRoute(startLocation, destination)` for that.
* You can create multiple activities that all extends MobilityProfileApp.