The Roam Flutter Plugin makes it quick and easy to build a
location tracker for your Flutter app. We provide powerful and
customizable tracking modes and features that can be used to collect
your users location updates.

Here’s a link to our example app :
[https://github.com/geosparks/roam-flutter/tree/master/example](https://github.com/geosparks/roam-flutter/tree/master/example)

**Install the plugin**
======================
Add following lines to your applications pubspec.yml:

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
dependencies:
  roam_flutter: ^1.0.0
```
Install the plugin using the following command:
``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
dependencies:
  flutter pub get
```
Alternatively, the code editor might support flutter pub get. Check the editor docs for your editor to learn more.

**Platform Configuration** 
==========================
**iOS**

To configure the location services, add following entries to the
**Info.plist** file.

![](https://gblobscdn.gitbook.com/assets%2F-LSIY5fR7w61d6wHf6iI%2F-LWA3HF19_HBBEZj1hrU%2F-LWA55gjYBsLYYd8f_Oi%2F4.png?alt=media&token=4feb38a5-d013-43ab-81a6-7b69f96e09c4)

Then, in your project settings, go to `Capabilities > Background Modes`
and turn on background fetch, location updates, remote-notifications.

![](https://gblobscdn.gitbook.com/assets%2F-LSIY5fR7w61d6wHf6iI%2F-LWA3HF19_HBBEZj1hrU%2F-LWA5AepQh8EoHoIB3xS%2F3.png?alt=media&token=9436cc91-33b6-4126-8629-c610d80bb281)

Then, go to Build Settings in the project targets and change 'Always
Embed Swift Standard Libraries' to 'Yes'.

**Initialize SDK** 
==================

Import the plugin in the main.dart file of your project

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
import 'package:roam_flutter/roam_flutter.dart';
```

Initialize the plugin with your `sdk key`.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
RoamFlutter.initialize(publishKey:'YOUR-SDK-KEY');   
```

Creating Users 
==============

Once the SDK is initialized, we need to *create* or *get a user* to
start the tracking and use other methods. Every user created will have a
unique GeoSpark identifier which will be used later to login and access
developer APIs. We can call it as GeoSpark userId.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: dart; gutter: false; theme: Confluence" data-theme="Confluence"}
RoamFlutter.createUser(description:'Joe',callBack: ({user}) {
// do something on create user
print(user);
});
```
The option *user description* can be used to update your user
information such as name, address or add an existing user ID. Make sure
the information is encrypted if you are planning to save personal user
information like email or phone number.

You can always set or update user descriptions later using the below
code.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
RoamFlutter.setDescription(description:'Joe');
```

If you already have a GeoSpark userID which you would like to reuse
instead of creating a new user, use the below to get user session.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
RoamFlutter.getUser(userId:'60181b1f521e0249023652bc',callBack: ({user}) {
// do something on get user
print(user);
});
```

**Request Permissions** 
=======================

Get location permission from the App user on the device. Also check if
the user has turned on location services for the device. 



Location Tracking 
=================


### Start Tracking 

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
RoamFlutter.startTracking(trackingMode: 'TRACKING-MODE');
```

Use the tracking modes while you use the startTracking method
`RoamFlutter.startTracking()`

### **Tracking Modes** 

Roam has three default tracking modes along with a custom version.
They differ based on the frequency of location updates and battery
consumption. The higher the frequency, the higher is the battery
consumption. 

<div class="table-wrap">

|          |                   |                    |                                |
| -------- | ----------------- | ------------------ | ------------------------------ |
| **Mode** | **Battery usage** | **Updates every ** | **Optimised for/advised for ** |
| Active   | 6% - 12%          | 25 ~ 250 meters    | Ride Hailing / Sharing         |
| Reactive | 3% - 6%           | 50 ~ 500 meters    | On Demand Services             |
| Passive  | 0% - 1%           | 100 ~ 1000 meters  | Social Apps                    |

</div>

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
//passive tracking
RoamFlutter.startTracking(trackingMode: 'passive');
// balanced tracking
RoamFlutter.startTracking(trackingMode: 'balanced');
// active tracking
RoamFlutter.startTracking(trackingMode: 'active');
```

### Custom Tracking Modes 

The SDK also allows you define a custom tracking mode that allows you to
customize and build your own tracking modes.

**iOS**

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
RoamFlutter.startTrackingCustom(allowBackground,pauseAutomatic,activityType,
                              desiredAccuracy,showBackIndicator,distanceFilter,accuracyFilter);
```

Example

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
RoamFlutter.startTrackingCustom(true,true,GeoSpark.ActivityType.FITNESS,
          GeoSpark.DesiredAccuracyIOS.BEST,true,10,10);
```

You may see a delay if the user's device is in low power mode or has
connectivity issues.

### Stop Tracking 

To stop the tracking use the below method.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
RoamFlutter.stopTracking();
```
