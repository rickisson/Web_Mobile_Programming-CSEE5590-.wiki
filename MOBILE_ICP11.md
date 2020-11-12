# ACCESSING HARDWARE COMPONENTS IN AN ANDROID SYSTEM.
This ICP concentrates on the some key hardware features of our Android phone. writing intents to activate and use the camera feature on our phones, writing to a file and storing the texts, activating our phones audio application and using google maps for location.
This application has four main activities, camera activity, location activity audio and storage activities.These four activities are controlled by the four buttons shown on the user interface below.

## The User Interface.
## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP11%20SOURCE%20AND%20DOCUMENTATION/2020-11-11%20(5).png)



## Location activity
This activity makes use of the goggle map API to access the location of the device. 
Also we have to set two important  permissions in the manifest file to enable this. Namely:
uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
Then using the longitudes and latitude, we can locate the device with a marker.

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP11%20SOURCE%20AND%20DOCUMENTATION/2020-11-11%20(1).png)

## Camera Activity
This activity involves using an intent to start the camera on the android phone and then take a picture.
Also we need to set the camera permission to allow access using--- uses-permission android:name="android.permission.CAMERA" />
When the picture has been taken, it is set to the Image view as a thumbnail.This is done by checking to see that the photo
was taken, and then setting imageBitmap

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP11%20SOURCE%20AND%20DOCUMENTATION/2020-11-11%20(2).png)


## Audio Activity
To make this work, we set the audio permission in the android Manifest using---uses-permission android:name="android.permission.RECORD_AUDIO" /> 
Here we are trying to use the devices microphone to record an audio.
It involves creating a new media recoder and giving it a bunch of methods A few of them are setAudioSource(), setAudioEncoder(),
setOutputFile(), prepare() and start().

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP11%20SOURCE%20AND%20DOCUMENTATION/2020-11-11%20(3).png)


## Storage Activity.
In this activity, we require some permissions like ---uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />. 
This enables us access the devices external storage. 
Then we use a FileOutputStream to save the data in bytes. Also we use a FileInputStream and a BufferReader to read them back into our app and rebuild our string using a StringBuilder.

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP11%20SOURCE%20AND%20DOCUMENTATION/2020-11-11%20(4).png)


