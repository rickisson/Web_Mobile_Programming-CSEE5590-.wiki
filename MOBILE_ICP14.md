# CALENDAR APPLICATION ON ANDROID DEVICES
In Android, Calendar View widget was added in API level 11(Android version 3.0) which means this view is only supported in the device that are running on Android 3.0 and higher version. It is used for displaying and selecting dates.The supported range of dates of this calendar is configurable. User can select a date by taping/clicking on it and also can scroll & find the calendar to a desired date. Developer can also set minimum and maximum date shown in calendar view.

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP14%20SOURCE%20AND%20DOCUMENTATION/Notification%20%E2%80%93%20CalendarActivity.java%20%5BNotification.app%5D%20Android%20Studio%2012_9_2020%2011_52_31%20AM.png)

## Getting the current date when calendar is loaded.
 The getDate(): This method is used to get the selected date of CalendarView in milliseconds
CalendarView simpleCalendarView = (CalendarView) findViewById(R.id.simpleCalendarView); // get the reference of CalendarView
long selectedDate = simpleCalendarView.getDate(); // get selected date in milliseconds.Below we get the current day of the week when the application starts up.

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP14%20SOURCE%20AND%20DOCUMENTATION/Notification%20%E2%80%93%20CalendarActivity.java%20%5BNotification.app%5D%20Android%20Studio%2012_9_2020%2011_55_49%20AM.png)

## Getting selected dates as input from user
 The setOnDateChangeListener(OnDateChangeListenerlistener): This method is used to set the listener to be notified upon selected date change.It changes the dates on the textview when the user makes a selection. These dates will be used to create the calendar event when a date is selected and the user clicks the blue button below. Also the blue button triggers the insert() method which inserts the dates and other things like description to the new event view.


## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP14%20SOURCE%20AND%20DOCUMENTATION/Notification%20%E2%80%93%20CalendarActivity.java%20%5BNotification.app%5D%20Android%20Studio%2012_9_2020%2011_55_02%20AM.png)


## Inserting selected Dates to the new event.
Here, when the button is clicked, it invokes the insert method which inserts the newly selected day, month and and year to the create event view. Also the developer can decide to put in more items on the new event view with the use of the put extra intents as shown in the screen shot below.
![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP14%20SOURCE%20AND%20DOCUMENTATION/Notification%20%E2%80%93%20CalendarActivity.java%20%5BNotification.app%5D%20Android%20Studio%2012_9_2020%2011_56_58%20AM%20(2).png)


## Output showing newly created event on the calendar
This is what the newly created event looks like depending on the calendar in the android application.
## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP14%20SOURCE%20AND%20DOCUMENTATION/Notification%20%E2%80%93%20CalendarActivity.java%20%5BNotification.app%5D%20Android%20Studio%2012_9_2020%2011_57_41%20AM.png)

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP14%20SOURCE%20AND%20DOCUMENTATION/Notification%20%E2%80%93%20CalendarActivity.java%20%5BNotification.app%5D%20Android%20Studio%2012_9_2020%2011_58_04%20AM.png)

## 