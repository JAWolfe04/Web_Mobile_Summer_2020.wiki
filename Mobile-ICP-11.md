* [Introduction](#Introduction)
* [Main Page](#Main-Page)
* [Location](#Location)
* [Camera](#Camera)
* [Audio](#Audio)
* [Storage](#Storage)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
[Source Code](https://umkc.box.com/s/ueml3igkextm23r9ranufk44cjk9p5ie)  

**Lesson Overview:**  
In this lesson, we will learn how to access the different components of the Android system such as the camera, location, and sensors. These can be incorporated in any apps to add more features in addition to apps that are built entirely on these components.  

**Use Case Description:**  
**Android Hardware:** Maps, Camera, Audio, Storage  

**Programming Elements:**  
Accessing the different hardware components of the Android system(location, camera, microphone, Accelerometer, Gyroscope)  

We have provided most of the code and you can update the given source code to complete the ICP. However, don't limit yourself to given example screens and you canbe more creative.  

1. **Google Maps:**
    a. Modify the LocationActivityclass to display user's current location with a marker on the map  
	b. Hint: Use Location service and Geocoder classes to complete the task
	c. Reference: https://developers.google.com/maps/documentation/android-api/current-place-tutorial

![Map Example](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/MapExample.png)  

2. **Camera:** Modify the CameraActivityclass to capture the image

![Camera Example](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/CameraExample.png)  

3. **Audio (microphone):** Modify the AudioRecordingActivityclass to record and reply the audio

![Audio Example](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/AudioExample.png)  

4. **Storage:** Modify the StorageActivityclass to store and display the stored text

![Storage Example](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/StorageExample.png)  

# Project Setup
[AndroidManifest.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Sources/app/src/main/AndroidManifest.xml)  
[google_maps_api.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Sources/app/src/main/res/values/google_maps_api.xml)  

Most of the project did not require many additions to get the app to the desired state. This wiki will only discuss the parts that were added. The first part was the adding permissions and google maps key, which is stored in the google_maps_api.xml:  

AndroidManifest.xml  
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="@string/google_maps_key" />
```

google_maps_api.xml  
```xml
<resources>
    <string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">AIzaSyCnp56voFyMZFYG9Vx460URmEnArAGLLOI</string>
</resources>
```

# Main Page
[MainActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Sources/app/src/main/java/com/webmobile/androidhardware/MainActivity.java)  

This activity did not require any additional code and looks like the following:  

![Main page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/MainPage.png)

# Location
[LocationActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Sources/app/src/main/java/com/webmobile/androidhardware/LocationActivity.java)  

This activity required requesting the GPS location then extracting the latitude and longitude from it to provide the coordinates for mapping:  

```java
userCurrentLocation.requestLocationUpdates(LocationManager.GPS_PROVIDER, 0, 0,
    userCurrentLocationListener);
Location location = userCurrentLocation.getLastKnownLocation(LocationManager.GPS_PROVIDER);
latitute = location.getLatitude();
longitude = location.getLongitude();
userCurrentLocationCorodinates = new LatLng(latitute, longitude);
```

The resulting map appears as follows:  

![Location Map](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/Map.png)

# Camera
[CameraActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Sources/app/src/main/java/com/webmobile/androidhardware/CameraActivity.java)  

This file did not require any alteration to achieve the desired running state. I suspect the page was intended to require the addition of the onclick to the Take Photo button but this was already implemented in the xml.  

![Initial Camera](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/PictureInitial.png)
![Camera Photo](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/PictureWithPicture.png)

# Audio
[AudioRecordingActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Sources/app/src/main/java/com/webmobile/androidhardware/AudioRecordingActivity.java)  

For this activity, the start recording functionality needed to be added. First, I created the MediaRecorder and setup the source, format, output file and encoding. Then I prepared the recorder and started recording:  

```java
mRecorder = new MediaRecorder();
mRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
mRecorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
mRecorder.setOutputFile(mFileName);
Log.e("Record Audio", mFileName);
mRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);

try {
    mRecorder.prepare();
} catch (IOException e) {
    Log.e(LOG_TAG, "Prepare failed");
}

mRecorder.start();
```

The resulting audio page is shown:  

![Audio Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/Audio.png)

# Storage
[StorageActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Sources/app/src/main/java/com/webmobile/androidhardware/StorageActivity.java)  

In this activity, I added the functionality to the saveTofile and retrieveFromFile. In the saveTofile, I read from the text from the textbox that the user entered. Then I save this text to a local file:  

```java
public void saveTofile(View v) throws IOException {
    // ICP Task4: Write the code to save the text
    FileOutputStream fos = openFileOutput(FILENAME, Context. MODE_APPEND);
    String msg = String.valueOf(txt_content.getText());
    fos.write(msg.getBytes());
    fos.close();
}
```

For the retrieveFromFile, I read from the previously saved file into a stream reader and append each line to the output textbox:  

```java
public void retrieveFromFile(View v) throws IOException {

    // ICP Task4: Write the code to display the above saved text
    FileInputStream fis = openFileInput(FILENAME);
    InputStreamReader inputStreamReader = new InputStreamReader(fis);
    BufferedReader bufferedReader = new BufferedReader(inputStreamReader);
    String receiveString= "";
    StringBuilder stringBuilder = new StringBuilder();
    while((receiveString = bufferedReader.readLine()) != null){
        stringBuilder.append(receiveString);
    }
    fis.close();
    String ret = stringBuilder.toString();
    contenttoDisplay.setText(ret);
    contenttoDisplay.setVisibility(View.VISIBLE);
}
```

The following shows the storage page before and after receiving input:  

![Initial Storage](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/StorageInitial.png)
![Opened Storage](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson11/Documentation/OpenedStorage.png)

# Issues
GenyMotion does not have microphone support on a Windows host. I decided to use Vysor as recommended to show my android phone screen, which did have microphone support.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/4AaRsLIdRgc/0.jpg)](https://www.youtube.com/watch?v=4AaRsLIdRgc)

# References
No references were used in the ICP