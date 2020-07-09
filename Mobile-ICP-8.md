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

The login page consists of a page heading, two text boxes and a button. The user is able to enter their username and password into each respective text box then press the button to attempt to login if the combination is correct otherwise the user will see a message indicating the login was unsuccessful. All text in the applications use the [strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/res/values/strings.xml) to handle localisations and avoid hard-coding the words in English.  

```xml
<resources>
    <string name="app_name">ICP8</string>
    <string name="login_title">Login Screen</string>
    <string name="login_name_hint">Enter your User Name</string>
    <string name="login_password_hint">Enter your Password</string>
    <string name="login_button">LOGIN</string>
    <string name="home_title">Home Screen</string>
    <string name="logoff_button">LOGOUT</string>
</resources
```

The first component is the page heading which was centered between the username text box and the top of the screen with a 16 pixel buffer, the text was set to the login_title key in the strings.xml and the size was increased to 36 pixels.  

```xml
<TextView
    android:id="@+id/textView"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_marginTop="16dp"
    android:layout_marginBottom="16dp"
    android:text="@string/login_title"
    android:textSize="36sp"
    app:layout_constraintBottom_toTopOf="@+id/editTextUsername"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintHorizontal_bias="0.5"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toTopOf="parent" />
```

The next components are the text boxes for the username and password. The username text box was set with a 16 pixel buffer around it, 300 pixels wide, positioned 43% vertically and a hint referencing the login_name_hint key in the strings.xml. The password text box was set with a 16 pixel buffer around it, 300 pixels wide, 40 pixels below the username text box and a hint referencing the login_password_hint key in the strings.xml.:  

```xml
<EditText
    android:id="@+id/editTextUsername"
    android:layout_width="300dp"
    android:layout_height="wrap_content"
    android:layout_marginStart="16dp"
    android:layout_marginLeft="16dp"
    android:layout_marginEnd="16dp"
    android:layout_marginRight="16dp"
    android:autofillHints=".AUTOFILL_HINT_USERNAME"
    android:ems="10"
    android:hint="@string/login_name_hint"
    android:inputType="textPersonName"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintHorizontal_bias="0.506"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toTopOf="parent"
    app:layout_constraintVertical_bias="0.43" />

<EditText
    android:id="@+id/editTextPassword"
    android:layout_width="300dp"
    android:layout_height="wrap_content"
    android:layout_marginStart="16dp"
    android:layout_marginLeft="16dp"
    android:layout_marginTop="40dp"
    android:layout_marginEnd="16dp"
    android:layout_marginRight="16dp"
    android:autofillHints=".AUTOFILL_HINT_PASSWORD"
    android:ems="10"
    android:hint="@string/login_password_hint"
    android:inputType="textPassword"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintHorizontal_bias="0.506"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toBottomOf="@+id/editTextUsername" />
```

The last component is the login button that was centered between the bottom of the password text box and the bottom of the screen with a 16 pixel buffer, the text is set to the login_button in the strings.xml and the onClick property calls the login function from the MainActivity.java:  

```xml
<Button
    android:id="@+id/button"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_marginTop="16dp"
    android:layout_marginBottom="16dp"
    android:background="#017A6F"
    android:onClick="login"
    android:text="@string/login_button"
    android:textColor="#FFFFFF"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintHorizontal_bias="0.5"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toBottomOf="@+id/editTextPassword" />
```

In the MainActivity.java, I created a login function that retrieves the username and password text box values then checks if they are not empty, if they are then a message is posted, and if they equal admin and password, if not a message is posted.  

```java
public void login(View view) {
    EditText username_view = (EditText)findViewById(R.id.editTextUsername);
    EditText password_view = (EditText)findViewById(R.id.editTextPassword);
    String username = username_view.getText().toString();
    String password = password_view.getText().toString();

    if(username.isEmpty()) {
        Toast empty_name = Toast.makeText(getApplicationContext(),
            "Username Required", Toast.LENGTH_SHORT);
        empty_name.show();
    } else if(password.isEmpty()) {
        Toast empty_password = Toast.makeText(getApplicationContext(),
                "Password Required", Toast.LENGTH_SHORT);
        empty_password.show();
    } else if(username.equals("admin") && password.equals("password")){
        startActivity(new Intent(this, Home.class));
    } else {
        Toast incorrect_login = Toast.makeText(getApplicationContext(),
               "Invalid Username/Password", Toast.LENGTH_SHORT);
        incorrect_login.show();
    }
}
```
The following page is the initial login page:  

![Login Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/LoginScreen.png)  

This page shows the message from an empty username:  

![Empty User Name](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/EmptyUsername.png)  

This screenshot shows the messgae from an empty password:  

![Empty Password](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/EmptyPassword.png)  

This shows the message for an invalid username/password combo:  

![Invalid Username/password](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/InvalidEntry.png)

# Home Page
[Home Page XML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/res/layout/activity_home.xml)  
[Home Page Java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/java/com/webmobile/icp8/Home.java)  
[Strings](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/res/values/strings.xml)  

The home page consists of a heading text, an image in the center of the page and a logoff button. Like the Login page, the home page also references keys in the [strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Sources/ICP8/app/src/main/res/values/strings.xml) for localisations. The first element is the image that is centered horizontally and vertically and shows the android icon:  

```xml
<ImageView
    android:id="@+id/imageView"
    android:layout_width="189dp"
    android:layout_height="204dp"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toTopOf="parent"
    app:srcCompat="@android:mipmap/sym_def_app_icon" />
```

The next element is the page heading that is centered horizontally and vertically between the top of the screen and the image, the text refers to the home_title key in the strings.xml and the font size is set to 36 pixels:  

```xml
<TextView
    android:id="@+id/textViewHomeTitle"
    android:layout_width="222dp"
    android:layout_height="47dp"
    android:layout_marginTop="16dp"
    android:layout_marginBottom="16dp"
    android:text="@string/home_title"
    android:textSize="36sp"
    app:layout_constraintBottom_toTopOf="@+id/imageView"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintHorizontal_bias="0.497"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toTopOf="parent" />
```

The logoff button is horizontally centered, centered between the bottom of the image and the bottom of the screen, sized to the text contents, the text references the logoff_button key in the strings.xml and the onClick property calls the Logoff function:  

```xml
<Button
    android:id="@+id/button2"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_marginTop="16dp"
    android:layout_marginBottom="16dp"
    android:background="#C30505"
    android:onClick="Logoff"
    android:text="@string/logoff_button"
    android:textColor="#FFFFFF"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toBottomOf="@+id/imageView" />
```

To apply the functionality to the logoff button, a Logoff function was created in Home.java to navigate back to the Login page:  

```java
public void Logoff(View view) {
    startActivity(new Intent(this, MainActivity.class));
}
```

The following is a screenshot of the home page:  

![Home Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson8/Documentation/HomeScreen.png)

# Issues
I originally setup Android Studio to use my android phone as recommended in the instructions, but when I began working on recording the demo, I found I that recording the screen on my phone would come with some difficulty. I then attempted to use the build-in android emulator in Android Studio but it was very, very slow as warned in the instructions. I attempted to increase the speed of the emulator by following various online tips but none were successful at increasing the speed to an acceptable level. I ultimately resolved to using the free personal version of [Genymotion](https://www.genymotion.com/fun-zone/) which is why there is a "Free for personal use" watermark on all of the screen captures.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/LLq0gTyR46c/0.jpg)](https://www.youtube.com/watch?v=LLq0gTyR46c)

# References
1. [Build Your First App](https://developer.android.com/training/basics/firstapp)
2. [Toasts Overview](https://developer.android.com/guide/topics/ui/notifiers/toasts)