* [Introduction](#Introduction)
* [Project Setup](#Project-Setup)
* [QueryUtils](#QueryUtils)
* [Earthquake Activity](#EarthquakeActivity)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction

**Lesson Overview:**  
This lesson helps in understanding some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.  

**Use Case Description:**  
Earthquake Info App: Displaying the recent earthquake information  

**Programming Elements:**  
RESTful Services, List View, Adapter, Recycling, Multi-Threading and Async Task  

**Source Code:**  
https://umkc.box.com/s/o74fmkqyxbyr3kvlwuh7a9br3fqkk09d  

**API endpoint:**  
https://earthquake.usgs.gov/fdsnws/event/1/  

**Earthquake Info App:**    
Create a mobile application with the following requirements.  

1. The main activity should be a list of earthquakes with information as shown below  

![Quake Reports](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson10/Documentation/Quake_Report.png)  

2. On clicking any item Earthquake, the user mustbe directed to the webpage of USGS which contains further information about the earthquake in the web browser.  

![Quake Web Link](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson10/Documentation/Quake_Web_Link.png)  

3. Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xmlto complete the functionality  

# Project Setup
[AndroidManifest.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson10/Sources/app/src/main/AndroidManifest.xml)  
This project required very few changes to the provided source code and thus I will only be discussing the elements that were changed. The first change was to add permission to the AndroidManifest.xml:  

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

# QueryUtils
[QueryUtils.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson10/Sources/app/src/main/java/com/webmobile/earthquakeinfoapp/QueryUtils.java)  

This file requires creating a URL request to get the info about the earthquake, reading the response and parsing the response from JSON to retrieve the data from the response. The first step involved creating a URL request, which included opening the connection, setting the request timeouts and method and checking the response code. Once the response was collected and processed, the connection was closed:  

```java
try {
    url = new URL(requestUrl);
    urlConnection = (HttpURLConnection) url.openConnection();
    urlConnection.setReadTimeout(10000);
    urlConnection.setConnectTimeout(15000);
    urlConnection.setRequestMethod("GET");
    urlConnection.connect();

    int code = urlConnection.getResponseCode();
    if(code != 200)
        Log.e(LOG_TAG, "Invalid Response:  " + code);

...
}
finally {
    if(urlConnection != null)
        urlConnection.disconnect();
    }
}
```  

Next, I read the response into the jsonResponse string to be parsed in the final step:  

```java
BufferedReader reader = new BufferedReader(new InputStreamReader(urlConnection.getInputStream()));
String line;
while((line = reader.readLine()) != null)
    jsonResponse += line;
```  

Finally,  the JSON response was parsed to extract the data into the intended fields:  

```java
try {
JSONObject jsonObject = new JSONObject(jsonResponse);
JSONArray jsonArray = jsonObject.getJSONArray("features");
for(int i = 0; i < jsonArray.length(); ++i) {
    JSONObject prop = jsonArray.getJSONObject(i).getJSONObject("properties");
    earthquakes.add(new Earthquake(
        prop.getDouble("mag"),
        prop.getString("place"),
        prop.getLong("time"),
        prop.getString("url")));
    }
} catch (JSONException e) {
    Log.e(LOG_TAG, "JSON Exception:  ", e);
}
```  

# EarthquakeActivity
[EarthquakeActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson10/Sources/app/src/main/java/com/webmobile/earthquakeinfoapp/EarthquakeActivity.java)  

In this file, I implement the intent to show the page for the selected earthquake link:  

```java
Intent intent = new Intent(Intent.ACTION_VIEW);
intent.setData(earthquakeUri);
startActivity(intent);
```

The resulting  site has a main page displaying the list of earthquakes:  

![Earthquake List](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson10/Documentation/Quake_Report.png)  

Clicking on one of these eathquakes , navigates the app to the page show the details of the earthquake:  

![Earthquake Info](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson10/Documentation/Quake_Web_Link.png)  

# Issues
There were no issues during this ICP

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/r6Yi6F9rnYo/0.jpg)](https://www.youtube.com/watch?v=r6Yi6F9rnYo)

# References
1. [HttpURLConnection: Android Tutorial](https://blog.codavel.com/how-to-integrate-httpurlconnection)