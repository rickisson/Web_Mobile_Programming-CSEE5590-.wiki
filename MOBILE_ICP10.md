# DEVELOPING AN EARTHQUAKE INFORMATION APPLICATION FOR ANDROID

## This project was about creating an earthquake  application. 
It involved making a GET request to an Earthquake API, fetching JSON data  from the API and parsing the JSON data to extract 
the magnitude, place and Time of earthquakes.The main activity  shows a list view of different earthquakes with their information.
Also, when an item is clicked on, a new intent is started and the user is directed to the webpage of USGS which contains more 
valuable information about the earthquake in the default web browser on the android phone.
Here are some code snippets to achieve this.

## CREATING A NEW URL AND MAKING A GET REQUEST USING THE OPENCONNECTION METHOD.
### ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP10%20SOURCE%20AND%20DOCUMENTATION/2020-11-05%20(5).png)

As you can see in the above snippet and Emulator, an earthquake list has been populated from the JSON data
and also we are using an adapter to  help convert data items into view items. The view items are displayed inside 
the listview.The next step is to write an intent to take the user to the website when a listview item is clicked.
this is how we do it below.

## CREATING AN INTENT TO OPEN WEBSITE WHEN LISTVIEW ITEM IS CLICKED ON.

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP10%20SOURCE%20AND%20DOCUMENTATION/2020-11-05%20(6).png)

As shown above, on clicking on any list view item ,the user is directed to the website which displays further information 
about the Earthquakes! 



