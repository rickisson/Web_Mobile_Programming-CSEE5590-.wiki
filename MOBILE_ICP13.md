# SPEECH TO TEXT AND TEXT TO SPEECH
This application is a virtual assistant in this case, a medical assistant which takes user input in the form of voice messages and converts them to text.
To achieve this we are going to call on Googles voice recognition software------android.speech package and a number of other things like
a) record audio permission (<uses-permission android:name="android.permission.RECORD_AUDIO"/> b) Get the speech recognizer and a recognitionListner, then set the speech recognizer to your listener, example-----sr= SpeechRecognizer.createSpeechRecognizer(this); sr.setRecognitionListener(new Recognitionlistener()); 

## 


