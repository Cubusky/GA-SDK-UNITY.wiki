The Unity implementation for the Game Analytics SDK requires users specify which platform they want to send data over. Unfortunately the platforms they allow are hard locked by the SDK. While it could be possible to extend their range of platforms, a much simpler approach is to reroute to another platform and in a sense "lie" to the SDK. So when playing on a Windows computer, we can tell the SDK that we are playing on an Android phone.

> By rerouting to another platform, the range of platforms that Game Analytics supports can virtually be extended to any platform on the market.

## Game Analytics Setup


## Rerouting Initializer
The easiest way to reroute to another platform would be to use the rerouting initializer. This component replaces the `GameAnalyticsATTListener` which would normally be used to initialize Game Analytics.

Platforms to the Game Analytics SDK are nothing more than keys. There is no need to worry about Linux data looking any different in the WSA web tool, so there is nothing to worry about when rerouting any of these platforms. 

Here is an example of how to configure the `GameAnalyticsReroutingInitializer` to send our console data to mobile platforms:

![Rerouting Initializer](https://github.com/Cubusky/GA-SDK-UNITY/assets/27729987/c522bb4b-6457-4ef6-acba-0a44733fae47)

Note that if we have Game Analytics set up to track data on Windows as well, it will pass the rerouters and initialize for Windows as normal.