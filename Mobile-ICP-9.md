* [Introduction](#Introduction)
* [Main Page](#Main-Page)
* [Summary Page](#Summary-Page)
* [Confirmation Page](#Confirmation-Page)
* [Localisation](#Localisation)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
[Starter Code](https://umkc.app.box.com/s/ozrztfw97yhvtf549cdlihjsjbhj3n2a)  

My Pizza: Pizza ordering app  

Understand the starter code given for ordering coffee and make a simple mobile application to order a pizza with the following requirements:  
1. The main activity should look as below (make suitable changes for pizza ordering app!). 
2. Add two more options for the toppings. 
3. Create the 'ORDER' and 'SUMMARY' buttons beside each other.
4. When clicked on 'SUMMARY' button, the summary should display in a new activity in a List View
5. When clicked on 'GO TO ORDER' button, the screen should navigate back to order screen
6. When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows

Note: Use Image, Button, Spinner, Checkbox, Radio Views and Relative/Linear Layouts for completing the task. And include appropriate icon for the app  

Refer the example output: Don't limit yourself to given example screens and you can be more creative.

![Example Pizza App](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Examples.png)

# Main Page
[Main Page XML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/layout/activity_main.xml)  
[Main Page Java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/java/com/webmobile/pizzaapp/MainActivity.java)  

![Initial Main Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Main_Initial.png)
![Filled out Main Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Main_Input.png)
# Summary Page
[Summary Page XML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/layout/activity_summary.xml)  
[Summary Page Java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/java/com/webmobile/pizzaapp/SummaryActivity.java)  

![Summery Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Order_page.png)

# Confirmation Page
[Confirmation Page XML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/layout/activity_confirmation.xml)  
[Confirmation Page Java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/java/com/webmobile/pizzaapp/ConfirmationActivity.java)  

![Initial Order Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Summary_Initial.png)
![Order Page with Email](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Order_Email.png)
![Email Notification](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Email_notification.png)

# Localisation
[strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/values/strings.xml)  
[English strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/values-en-rUS/strings.xml)  
[French strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/values-fr-rFR/strings.xml)  

# Issues
It trying to implement the emailing functionality, I found that if I navigated to another activity the emailing would never finish.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/LHPI_Hm5imE/0.jpg)](https://www.youtube.com/watch?v=LHPI_Hm5imE)

# References
1. [Passing Data Between Activities in Android Application— For Beginners](https://medium.com/@gowthamy/passing-data-between-activities-in-android-application-for-beginners-1313a6cbb55a)