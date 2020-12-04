# SPEECH TO TEXT AND TEXT TO SPEECH
This application is a virtual assistant , in this case, a medical assistant which takes user input in the form of voice messages and converts them to text.
To achieve this we are going to call on Googles voice recognition software------android.speech package and a number of other things like
(a) record audio permission (<uses-permission android:name="android.permission.RECORD_AUDIO"/> (b) Get the speech recognizer and a recognitionListner, then set the speech recognizer to your listener, example-----sr= SpeechRecognizer.createSpeechRecognizer(this); sr.setRecognitionListener(new Recognitionlistener()); 

## 
![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2013%20SOURCE%20AND%20DOCUMENTATION/tts-initisl.PNG)


#  Creating The Recognizer Intents
Here we start our intents, the recognizer intents to recognize speech and also we can put extra intents to recognize different languages and also if we want we can add an extra intent to display a message when the application starts, or once the app is available for use. In this case, we have a welcome message saying "Hello, how can i help you" 

## 





