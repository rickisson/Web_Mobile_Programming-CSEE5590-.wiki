# WORKING WITH SQLITE AND FIREBASE DATABASES
This weeks mobile project is on Databases for mobile applications. In this project we show how you can implement some crude database operations
like updating and deleting databases. The first use case is on FireBase. This is a widely used database, and it has a high approval rating amongst users.
To start using Firebase, you need to sign up on fireBase, create a new project and add your mobile application to the platform. In this task we are implementing a signup/signing in with FireBase. Users and some of their information will be displayed on the database and we will add a logout and delete feature to delete users from the Firebase.

## Firebase creation and platform showing users and some user data

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2012%20SOURCE%20AND%20DOCUMENTATION/2020-11-18%20(2).png)

## Realtime database
## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2012%20SOURCE%20AND%20DOCUMENTATION/2020-11-19%20(2).png)


## Adding a delete feature and Logout button
Here we are going to use one of the crude database operations, 
the delete method to remove users from the database.
This is how it is implemented below in the code. 
when the delete button is clicked, the delete method is triggered and the user will be removed 
from the Firebase database. The Logout button is implemented with an intent to redirect to the home page activity.


![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2012%20SOURCE%20AND%20DOCUMENTATION/2020-11-18%20(5).png)
## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2012%20SOURCE%20AND%20DOCUMENTATION/2020-11-18%20(1).png)


# SQLite DATABASE
The SQLite use case is an Employee and Employer database which stores employee and employer information such as first name, last name, date of birth 
and other details.To implement this a database was created and a table was also created. The android.database.sqlite contains the SQLite database management classes that an application would use to manage its own private databse.openOrCreateDatabase method will open an existing database or create one in the application data area and the execSQL() method can be used to create tables. The below code snippet shows how to use the delete method to delete the whole database.

## ![image](https://github.com/rickisson/Eric_Demo/blob/master/ICP%2012%20SOURCE%20AND%20DOCUMENTATION/2020-11-19.png)


 