## Wrappers
Wrappers are used to add support for additional platforms should you need it. All events you send via Game Analytics will eventually reach the wrapper, which handles the actual sending of the event on a per-platform basis.

Provided you have the Game Analytics SDK installed as a local package (i.e. you can make changes), you can add a custom wrapper by doing the following:
1. Under `GA-SDK-Unity/Runtime/Scripts/Wrapper`, create a new C# file. Call it something like `GA_XboxWrapper`.
2. Paste the following:

```csharp
namespace GameAnalyticsSDK.Wrapper
{
    public partial class GA_Wrapper
    {
#if (!UNITY_EDITOR) && (PLATFORM_1 || PLATFORM_2)
#endif
    }
}
```

3. Implement all functions based on what your platform requires.