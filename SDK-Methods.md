# Listeners

Now that the location tracking is set up, you can subscribe to locations
and events and use the data locally on your device or send it directly
to your own backend server.

To do that, you need to set the location and event listener to `true`
using the below method. By default the status will set `false` and needs
to be set `true` in order to stream the location and events updates to
the same device or other devices.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
Roam.toggleListener(locations: true,events: true,callBack: ({user}) {
                          //Do something with user
                          print(user);
                        });
```

</div>

</div>

You can also get the current status of listeners with the below method.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
Roam.getListenerStatus(callBack: ({user}) {
                      //Do something with user
                      print(user);
                    });
```

</div>

</div>

# Subscribe Location and Trip Status

Now that you have enabled the location listener, use the below method to
subscribe to your own or other user's location updates and events. 

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
//subscribe to own location updates
Roam.subscribeLocation();

//subscribe to other user's location updates
Roam.subscribeUserLocation("ROAM-USER-ID");

//subscribe to trip status
Roam.subscribeTripStatus("ROAM-TRIP-ID");
```
</div>

</div>

You should set the location and event listener to `false` if you do not
need to stream the user location.

# Toggle Event Flags

To listen to events on the server-side, you should enable events for the
user using the method
below.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
Roam.toggleEvents(location: true,geofence: true,trips: true,movingGeofence: true,callBack: ({user}) {
                          //Do something with user
                          print(user);
                        });
```

</div>

</div>

# Trips

Use the below code to create a trip directly from the SDK. Set
**Boolean** value `true` to create offline trip and `false` to create
online trip.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
Roam.createTrip(isOffline: false,callBack: ({trip}) {
                          //Do something with trip
                          print(trip);
                        });
```
</div>

</div>

Use the below code to start the trip with the previously created trip
id.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
Roam.startTrip(tripId: <TRIP-ID>);
```

</div>

</div>

Use the below code to pause the trip with the previously started trip
id.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
Roam.pauseTrip(tripId: <TRIP-ID>);
```

</div>

</div>

To resume the trip.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
Roam.resumeTrip(tripId: <TRIP-ID>);
```

</div>

</div>

To end the trip.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
Roam.endTrip(tripId: <TRIP-ID>);
```

To get the trip summary.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` dart
Roam.getTripSummary(tripId: <TRIP-ID>);
```
