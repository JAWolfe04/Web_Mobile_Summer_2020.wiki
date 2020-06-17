* [Introduction](#Introduction)
* [Responsive Web Design](#Responsive-Web-Design)
* [Rock, Paper, Scissors](#Rock-Paper-Scissors)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
The purpose of this lesson is to utilize Bootstrap, specifically Grid Layout, to develop a responsive web page and Javascript to create a dynamic web page. The first task involves the development of a responsive web page with Bootstrap Grid Layout. The second task is to develop a dynamic web page using Javascript to build a Rock, Paper, Scissors game.

#### Responsive Web Design
The purpose of this task is utilize the components of Bootstrap Grid Layout for a Responsive Web Design.
1. Create a page that looks like the [mockup](https://umkc.app.box.com/s/3dyuonbzl1b4s4c065cxg07tm23bp272)
2. Download the starter code from [here](https://umkc.app.box.com/s/gwzq9qy30wswl52q1rmqzrokyb8hxjyy)
3. Find the closest possible font to the one in the mockup and replace the existing font with it (Hint: Visit https://fonts.google.com/ and look for "Play", "Rambla", "Lato", "Orbitron". One of them might be the font we need!)
4. Two colored squares and their respective hexadecimal numbers are given on the left side serve as only a reference for the colors used for the text content in the mockup
5. Enter your name in h1 and designation in h3
6. Replace all the placeholder images with suitable images of the same size reflecting you and your projects. Feel free to use the sample images provided
7. Replace the content of headings App1, App2, App3, App4 with suitable headings of your projects & provide their github links in the corresponding links
8. Make all the elements in the page responsive & align its content as shown in the output sample with the aforementioned using bootstrap

#### Rock, Paper, Scissors
The purpose of this task is to build a Rock, Paper, Scissors game through a dynamic web page using Javascript.
1. Build the game of rock paper scissors using JavaScript
2. A basic [UI](https://umkc.app.box.com/s/h2mdl2hmaly7lr0t6h4fz4479146aqy7) with buttons will be necessary
3. Hint: You can use a random number generator and conditional statements to build the application(by comparing the numbers)

# Responsive Web Design
[HTML Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson3/Sources/RWD%20Task/input/input.html)  
[CSS Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson3/Sources/RWD%20Task/css/style.css)  

The first step was to import Bootstrap and link custom CSS style file:  
```HTML
<!-- Latest compiled and minified CSS -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css">
    <!-- jQuery library -->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <!-- Latest compiled JavaScript -->
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js"></script>
    <!-- Custom CSS -->
    <link rel="stylesheet" type="text/css" href="../css/style.css">
```

Next, the contents of the body were placed into a Bootstrap container and divided into rows and columns:  
```HTML
<body>
<div class="container">
    <div class="row">
        <div class="col-lg-4"> Content...
        </div>
    </div>
    .
    .
    .
</div>
</body>
```

Next the images were linked and made responsive by using the Bootstrap "img-fluid" class and also setting the width to 100% to fit to the width of the column:  
```HTML
<img class="img-fluid" src="../SampleImages/image.png" width="100%">
```

Then the custom CSS text classes were added to the texts that needed the styling with texts needing a dark gray getting "drkGrayText" and light gray getting "ltgrayText" and the correct text alignment was added to each element.  
```HTML
<h2 class="ltgrayText">Featured Work </h2>
...
<h3 class="drkGrayText text-center">FOG</h3>
```

The respective CSS definitions were also created. Lato was determined to be the closest font of the hints that matched the mock-up. The Lato font family was imported from Google Fonts.  
```CSS
@import url('https://fonts.googleapis.com/css?family=Lato');

.ltgrayText {
    font-family: Lato;
    color: #BCBBBB;
}

.drkGrayText {
     font-family: Lato;
     color: #666656;
}
```

Then a horizontal rule was added to the HTML and received styling reflecting the mock-up.  
```CSS
hr {
    border-width:5px;
    margin-top: 0px;
}
```

Finally, personal information was added such as Name, position and featured projects:  
```HTML
<h1 class="drkGrayText text-right">JONATHAN WOLFE</h1>
<h3 class="drkGrayText text-right">FULL-STACK DEVELOPER</h3>
.
.
.
<h3 class="drkGrayText text-center">FOG</h3>
<p class="text-center"><a class="drkGrayText" href="https://github.com/JAWolfe04/Fog">
                https://github.com/JAWolfe04/Fog</a></p>
```

The resulting web page appears as the following and is responsive to window resizing:  

![RWD Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson3/Documentation/RWD_Task.png)

# Rock, Paper, Scissors
![Start Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson3/Documentation/RPS_Task_1.png)  
![Finish Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson3/Documentation/RPS_Task_2.png)  

# Issues
* Text color provided for the Responsive Web Design page was not correct. Determined correct color with image editors.
* Text fonts suggested are not accurate, chose the closest which as Lato.
* Mock-up is not an accurate depiction of the expectations for the ICP.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/J73ruiht0ps/0.jpg)](https://www.youtube.com/watch?v=J73ruiht0ps)

# References
1. [BS4 Get Started](https://www.w3schools.com/bootstrap4/bootstrap_get_started.asp)
2. [JS Where To](https://www.w3schools.com/js/js_whereto.asp)
3. [Window: DOMContentLoaded event](https://developer.mozilla.org/en-US/docs/Web/API/Window/DOMContentLoaded_event)
4. [The HTML DOM Document Object](https://www.w3schools.com/jsref/dom_obj_document.asp)
5. [HTML DOM Events](https://www.w3schools.com/jsref/dom_obj_event.asp)