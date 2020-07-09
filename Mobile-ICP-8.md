* [Introduction](#Introduction)
* [Login Page](#Login-Page)
* [Home Page](#Home-Page)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
Simple Login: Create a basic login application  
Understand the starter code given for text view, button view and make a simple login application with the following requirements:  
1. The main activity should look as below (make suitable changes to the login app!).
2. Create the 'LOGIN' button in login screen
3. When clicked on 'LOGIN' button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user
4. Create the 'LOGOUT' button in welcome screen
5. When clicked on 'LOGOUT' button, the screen should navigate to login screen 

Refer the example output: Don't limit yourself to given example screens and you can be more creative.  

![Example Login App](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/Example.png)

# Login Page
[Login Page XML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/res/layout/activity_main.xml)  
[Login Page Java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/java/com/webmobile/icp8/MainActivity.java)  
[Strings](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/res/values/strings.xml)  

![Login Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/LoginScreen.png)
![Empty User Name](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/EmptyUsername.png)
![Empty Password](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/EmptyPassword.png)
![Invalid Username/password](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/InvalidEntry.png)

# Home Page
[Home Page XML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/res/layout/activity_home.xml)  
[Home Page Java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/java/com/webmobile/icp8/Home.java)  
[Strings](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/res/values/strings.xml)  

![Home Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/HomeScreen.png)

# Issues
I originally setup Android Studio to use my android phone as recommended in the instructions, but when I began working on recording the demo, I found I that recording the screen on my phone would come with some difficulty. I then attempted to use the build-in android emulator in Android Studio but it was very, very slow as warned in the instructions. I attempted to increase the speed of the emulator by following various online tips but none were successful at increasing the speed to an acceptable level. I ultimately resolved to using the free personal version of [Genymotion](https://www.genymotion.com/fun-zone/) which is why there is a "Free for personal use" watermark on all of the screen captures.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/LLq0gTyR46c/0.jpg)](https://www.youtube.com/watch?v=LLq0gTyR46c)

# References
1. [Build Your First App](https://developer.android.com/training/basics/firstapp)
2. [Toasts Overview](https://developer.android.com/guide/topics/ui/notifiers/toasts)