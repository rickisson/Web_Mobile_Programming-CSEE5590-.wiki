# MEDICAL ASSISTANT WITH SPEECH TO TEXT
This application is a virtual assistant , in this case, a medical assistant which takes user input in the form of voice messages and converts them to text.
To achieve this we are going to call on Googles voice recognition software------android.speech package and a number of other things like
(a) record audio permission (<uses-permission android:name="android.permission.RECORD_AUDIO"/> (b) Get the speech recognizer and a recognitionListner, then set the speech recognizer to your listener, example-----sr= SpeechRecognizer.createSpeechRecognizer(this); sr.setRecognitionListener(new Recognitionlistener()); Also, once the speaker button is pressed, it calls our startVoicInput method which is where we start our intents.

## 
![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2013%20SOURCE%20AND%20DOCUMENTATION/tts-initisl.PNG)


#  Creating The Recognizer Intents
Here we start our intents, the recognizer intents to recognize speech and also we can put extra intents to recognize different languages and also if we want we can add an extra intent to display a message when the application starts, or once the app is available for use. In this case, we have a welcome message saying "Hello, how can I help you" 

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2013%20SOURCE%20AND%20DOCUMENTATION/recognizer%20intent.PNG)


# On Activity Results
After starting our intents, assuming we have some results, that is when the user hits the speaker button and sends a voice message. If the results are not NULL and the resultCode  is okay, we wana get the string array results and display them on the Text view with the setText() method and after that we will call the response() method which will take care of all our conditional statements. Depending on what we want the response to be for each match.

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2013%20SOURCE%20AND%20DOCUMENTATION/onresults.PNG)

## Getting Name of User and Checking responses that Match with voice inputs
This is the final stage where we call on the name method to extract the name from the text and and also call on the responses method to check for corresponding matches and respond based on what the user says. One could probably use switch statements here or just a bunch of if else statements for each condition as shown below in the code snippet.

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2013%20SOURCE%20AND%20DOCUMENTATION/conditionals.PNG)


# Screenshots of speech to text in action 

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2013%20SOURCE%20AND%20DOCUMENTATION/phone1.jpg)

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2013%20SOURCE%20AND%20DOCUMENTATION/phone2.jpg)

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2013%20SOURCE%20AND%20DOCUMENTATION/phone4.jpg)







