LiteDB is now a portable library too. You can run LiteDB in UWP 8.1/10, Xamarin (iOS/Android) or any platform that uses Portable framework.

To use platform version of LiteDB, you must use `LiteDB.Core` from Nuget or via source code in Github.

```
Install-Package LiteDB.Core
```

In portable platform, you must initialize portable platform class. This class contains all implementations for each platform that LiteDB supports. You also make you own platform implementation, just using `ILitePlatform`.

In your multi platform project (your core app), you will use only `LiteDB.Core.dll` - a lib that contains no implementation specific implementation.

When you write a specific platform project, you must initialize platform before use:

```C#
// android
LitePlatform.Initialize(new LitePlatformAndroid());

// ios
LitePlatform.Initialize(new LitePlatformiOS());

// windows store
LitePlatform.Initialize(new LitePlatformWindowsStore());

// full .net (4.5)
LitePlatform.Initialize(new LitePlatformFullDotNet());
```

Each platform has a different combination of resources, like reflection, disk access and encryption, using an own `LiteDB.Platform.dll` version.