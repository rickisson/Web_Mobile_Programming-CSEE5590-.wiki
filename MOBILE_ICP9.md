# DEVELOPING FOOD ORDERING APPLICATION FOR ANDROID
In this application, i created a pizza ordering app with Android Studio. The main activity has two buttons,
an Order button and a Summary button and three check boxes for selecting pizza toppings. The summary button displays the summary of the order  in a new activity in a list view. When clicked the G0-to-order button on the summary page takes you back to the order view and the order button when clicked, gives the option to send an email with the summary of the order.
Here are some some code snippets for creating this application

## creating methods for the Order and Summary buttons.
![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP9%20SOURCE%20AND%20DOCUMENTATION/orderbuttonmethods.png)

## Using intents to navigate to Summary page and back to Order view

![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP9%20SOURCE%20AND%20DOCUMENTATION/newactivity.png)

## Using Implicit Intent to activate email app and send email of Order Summary and Explicit intent to redirect to Summary view
Explicit intents Specify the component to start by name (the fully-qualified class name) while Implicit Intents
Do not name a specific component, but instead declare a general action to perform

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP9%20SOURCE%20AND%20DOCUMENTATION/Explicit%26implicitintents.png)

