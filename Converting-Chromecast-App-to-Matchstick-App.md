To convert an existing Chromecast App to Matchstick App, developers can follow the steps:
#  Android
* Import three libraries of Matchstick(https://github.com/openflint/flint-android-sender-sdk) into project:
```
    android-support-v7-appcompat 
    android-support-v7-mediarouter
    flint_sdk_android
```
* Add permission in AndroidManifest:
```
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.INTERNET" />
```
* Add service in AndroidManifest:
```
    <service
        android:name="tv.matchstick.flint.service.FlintDeviceService"
        android:exported="false">

        <intent-filter>
            <action android:name="android.media.MediaRouteProviderService" />
        </intent-filter>
    </service>
```
* We need set Application's ID first. The Id can be one of them:
    * Start with "~": Sender app will use flint internal IPC mechanism to communicate with receiver app.
    * Not start with "~": Standard DIAL application ID, Sender app will use customized IPC like raw socket or cloud service to communicate with receiver app.
For example:
``` 
   Flint.setApplicationId("~flintplayer"); // Flint default receiver player
   Flint.setApplicationId("YouTube"); // To launch YouTube TV receiver app
```
* Modify all of package names of chromecast to Matchstick api, such as:
```
    com.google.android.gms.cast.Cast -> tv.matchstick.flint.Flint
    com.google.android.gms.cast.CastDevice -> tv.matchstick.flint.FlintDevice
    com.google.android.gms.common.api.GoogleApiClient -> tv.matchstick.flint.FlintManager
    com.google.android.gms.cast.CastMediaControlIntent -> tv.matchstick.flint.FlintMediaControlIntent
    com.google.android.gms.cast.Cast.ApplicationConnectionResult -> tv.matchstick.flint.Flint.ApplicationConnectionResult 
    com.google.android.gms.cast.ApplicationMetadata  -> tv.matchstick.flint.ApplicationMetadata
    com.google.android.gms.common.api.ResultCallback  -> tv.matchstick.flint.ResultCallback
    com.google.android.gms.common.api.Status  -> tv.matchstick.flint.Status
    com.google.android.gms.cast.Cast.MessageReceivedCallback -> tv.matchstick.flint.Flint.MessageReceivedCallback 
    com.google.android.gms.cast.MediaInfo -> tv.matchstick.flint.MediaInfo
    com.google.android.gms.cast.RemoteMediaPlayer -> tv.matchstick.flint.RemoteMediaPlayer
    com.google.android.gms.common.images.WebImage -> tv.matchstick.flint.images.WebImage
    com.google.android.gms.cast.Cast.CastOptions.Builder -> tv.matchstick.flint.Flint.FlintOptions.Builder
``` 
* When launching receiver app, the Receiver App ID should be replaced with real URL address, such as:
```
    Cast.CastApi.launchApplication(mApiClient, “CC1AD845”, relaunchIfRunning) -> Flint.FlintApi.launchApplication(mApiClient, “http://openflint.github.io/flint-player/player.html”, relaunchIfRunning)
```
* Need make a new receiver app with Matchstick Receiver SDK:

https://github.com/openflint/flint-web-sdk 

* Simple code of a media player app:

https://github.com/openflint/simple-player-demo
