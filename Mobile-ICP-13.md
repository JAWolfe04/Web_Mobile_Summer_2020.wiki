* [Introduction](#Introduction)
* [Project Setup](#Project-Setup)
* [Main Page](#Main-Page)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
**Lesson Overview:**  
In this lesson, we are going to discussspeech to text and text to speech applications.  

**Use Case Description:**  
Text to speech and speech Recognizer  

**Programming elements:**  
Speech to Text and Text to Speech  

**Source Code:**  
https://umkc.box.com/s/qtuzr2vdw5bic4t0ess48trt7yvu4bm4  

Create a Medical Assistant Application in the following steps:  
1. Use the layout given in the second use case speech to text.
2. As soon as the app opens,it should say hello
3. Then the user clicks on the mic button to say hello
4. Once the user said hello, the app should speak, "what is your name?"
5. Then the user clicks on the mic button to say, "My name is" + &lt;your name&gt;
6. Extract the name of the user and then save it as editor level.

```java
private SharedPreferences preferences;
private SharedPreferences.Editor editor;
preferences = getSharedPreferences(PREFS,0);

editor = preferences.edit();
editor.putString(NAME,<extracted name>).apply();
NAME = "name";
```

7. Also, show the name on the screen 
8. When the user asks the following questions, appropriate answers should be given:

**Implement any three of these:**  
| Question                                 | Answer                                                |
| ---------------------------------------- | ----------------------------------------------------- |
| I am not feeling good. What should I do? | I can understand. Please tell your symptoms in short. |
| Thank you, my Medical Assistant          | Thank you too + &lt;user name&gt; + Take care               | 
| What time is it?                         | The time is + &lt;current time&gt;                          | 
| What medicines should I take?            | I think you have a fever. Please take this medicine.  |

**Hint: (Java code to get time)**  
```java
SimpleDateFormat sdfDate = new SimpleDateFormat("HH:mm");//dd/MM/yyyy
Date now = new Date();
String[] strDate = sdfDate.format(now).split(":");
if(strDate[1].contains("00"))
    strDate[1] = "o'clock";
system.out.println("The time is " + sdfDate.format(now));
```

# Project Setup
[strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson13/Sources/ICP13/app/src/main/res/values/strings.xml)  

The strings used in the UI refer to the localisations in the strings.xml:  

```xml
<resources>
    <string name="app_name">ICP13</string>
    <string name="hint">Tap on mic to start</string>
    <string name="record_desc">Record Message</string>
</resources>
```

Then I added an icon for the microphone button:  

![ic_microphone.png](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson13/Sources/ICP13/app/src/main/res/drawable-hdpi/ic_microphone.png)

# Main Page
[activity_main.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson13/Sources/ICP13/app/src/main/res/layout/activity_main.xml)  
[MainActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson13/Sources/ICP13/app/src/main/java/com/webmobile/icp13/MainActivity.java)  

The UI contains an area to display statements by the user a button to record a statement:  

```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_above="@+id/btnSpeakContainer"
        android:layout_alignParentTop="true"
        android:layout_marginBottom="20dp"
        android:padding="20dp">

        <TextView
            android:id="@+id/voiceInput"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:forceHasOverlappingRendering="true"
            android:textAppearance="@style/TextAppearance.AppCompat.Medium"/>
    </ScrollView>

    <LinearLayout
        android:id="@+id/btnSpeakContainer"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:background="#f5f5f5"
        android:gravity="center_horizontal"
        android:orientation="vertical"
        android:padding="20dp">

        <ImageButton
            android:id="@+id/btnSpeak"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:background="@null"
            android:padding="16dp"
            android:scaleType="fitCenter"
            android:src="@drawable/ic_microphone"
            android:onClick="startVoiceInput"
            android:contentDescription="@string/record_desc" />

        <TextView
            android:id="@+id/textView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="10dp"
            android:text="@string/hint" />
    </LinearLayout>
</RelativeLayout>
```

The first part was to setup the ability to store the name of the user and initialize the text-to-speech(TTS):  

```java
pref = getSharedPreferences("preferences", 0);
editor = pref.edit();

textToSpeech = new TextToSpeech(this, new TextToSpeech.OnInitListener() {
    @Override
    public void onInit(int i) {
        textToSpeech.setLanguage(Locale.US);
        toSpeech("Hello");
    }
});
```

Next, I created the functionality to record user statements:  

```java
public void startVoiceInput(View view) {
    Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
    intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);
    intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE, Locale.getDefault());
    intent.putExtra(RecognizerIntent.EXTRA_PROMPT, "Hello, How can I help you?");
    try {
        startActivityForResult(intent, 100);
    } catch (ActivityNotFoundException a) {
        Toast.makeText(this, "Unable to start voice input", Toast.LENGTH_SHORT);
    }
}
```

Then I added a callback to receive and interpret the result of the recorded voice input. This checks if the input is valid then prints it to the screen then passes it to the speechHandler function to interpret and respond to the recorded statement:  

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    if(requestCode == 100 && resultCode == RESULT_OK && null != data) {
        ArrayList<String> result = data.getStringArrayListExtra(RecognizerIntent.EXTRA_RESULTS);
        ((TextView)findViewById(R.id.voiceInput)).setText(result.get(0));
        speechHandler(result.get(0).toLowerCase());
    }
}
```

Finally, I created a handler to interpret and respond to specific statements:  

```java
private void speechHandler(String phrase) {
    if(phrase.contains("hello")) {
        toSpeech("what is your name");
    } else if(phrase.contains("my name is")) {
        String[] words = phrase.split(" ");
        String name = words[words.length - 1];
        editor.putString("NAME", name).apply();
        toSpeech("Hello, " + name);
    } else if(phrase.contains("i am not feeling good what should i do") ||
        phrase.contains("i'm not feeling good what should i do")) {
            toSpeech("I can understand. Please tell your symptoms in short.");
    } else if(phrase.contains("thank you my medical assistant")) {
        toSpeech("Thank you too, " + pref.getString("NAME", null) + ". Take care");
    } else if(phrase.contains("what time is it")) {
        SimpleDateFormat sdfDate = new SimpleDateFormat("hh:mm:a");//dd/MM/yyyy
        Date now = new Date();
        String[] strDate = sdfDate.format(now).split(":");
        if(strDate[1].contains("00"))
            strDate[1] = "o'clock";
        Log.e("Time", "The time is " + TextUtils.join(" ", strDate));
        toSpeech("The time is " + TextUtils.join(" ", strDate));

    } else if(phrase.contains("what medicines should i take") ||
        phrase.contains("what medicine should i take")) {
            toSpeech("I think you have a fever. Please take this medicine.");
    }
}

private void toSpeech(String phrase) {
    textToSpeech.speak(phrase, TextToSpeech.QUEUE_FLUSH, null);
}
```

# Issues
Microphone only works on phone and not emulator thus I used my phone.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/XT3auj9gaLg/0.jpg)](https://www.youtube.com/watch?v=XT3auj9gaLg)

# References
No references used for this ICP