The Unity implementation for the Game Analytics SDK requires users specify which platform they want to send data over. Unfortunately the platforms they allow are hard locked by the SDK. While it could be possible to extend their range of platforms, a much simpler approach is to reroute to another platform and in a sense "lie" to the SDK. So when playing on a Windows computer, we can tell the SDK that we are playing on an Android phone.

> By rerouting to another platform, the range of platforms that Game Analytics supports can virtually be extended to any platform on the market.

## Rerouting Initializer
The easiest way to reroute to another platform would be to use the rerouting initializer. This component replaces the `GameAnalyticsATTListener` which would normally be used to initialize Game Analytics.

Platforms to the Game Analytics SDK are nothing more than keys. There is no need to worry about Linux data looking any different in the WSA web tool, so there is nothing to worry about when rerouting any of these platforms. 

Here is an example of how to configure the `GameAnalyticsReroutingInitializer` to send our console data to mobile platforms:

![Rerouting Initializer](https://github.com/Cubusky/GA-SDK-UNITY/assets/27729987/c522bb4b-6457-4ef6-acba-0a44733fae47)

Note that if we have Game Analytics set up to track data on Windows as well, it will pass the rerouters and initialize for Windows as normal.

### Game Analytics Misconceptions
Whilst it seems counterintuitive, you do not need to do any additional setup within Game Analytics. A previously defined platform for a game holds no bearing on what kind of data it will be able to receive. Even within Unity, the SDK allows for games designated as "PlayStation" to be connected to "iOS".

Essentially, these platforms are nothing more than a tag. This can make it confusing to work with them for both developers and designers. In order to instruct your team on game analytics correctly, clarify to them the following:
- The `Game Key` and `Secret Key` are the only things that are important.
- The `Platform` in the web tool has nothing to do with the `Platform` in Unity.
- The `Platform` in the web tool is not important.
- The `Platform` in Unity is only used to decide what `Game Key` and `Secret Key` to use.

> Make your team repeat these rules if necessary.