# The Mobility Profile API

This is documentation for developers. Here you can find instructions on how to integrate Mobility Profile to your navigation application.  
[Repository for the Mobility Profile API.](https://github.com/ZMaster13/Mobility-Profile-API)

## Usage

You can use the Mobility Profile API to transmit messages between your application and Mobility Profile. The API receives route suggestions from Mobility Profile and sends back destinations the user accepted or typed in to make further suggestions more accurate. 

The Mobility Profile API works in the following way:  
> The user opens a navigation application. The application calls the Mobility Profile API to make a request to Mobility Profile for a most likely destination. Mobility Profile calculates the destination and sends it back to the API. The navigation application can then retrieve the destination from the Mobility Profile API and fill it in the search box.  

> Once the user has either accepted the destination or typed in a different one, it is send to Mobility Profile via the Mobility Profile API.

## Getting Started
 
