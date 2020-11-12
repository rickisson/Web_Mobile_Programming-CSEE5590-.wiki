# ACCESSING HARDWARE COMPONENTS
This ICP concentrates on the some key hardware features of our Android phone. writing intents to activate and use the camera feature on our phones, writing to a file and storing the texts, activating our phones audio application and using google maps for location.
This application has four main activities, camera activity, location activity audio and storage activities.

## Location activity
This activity makes use of the goggle map API to access the location of the device. Also we have to set two important locations in the manifest file to enable this. Namely:
 <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
Then using the longitudes and latitude, we can locate the device with a marker.

## 