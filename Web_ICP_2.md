* [Introduction](#Introduction)
* [Issues](#Issues)
* [HTML Task](#HTML-Task)
* [Google Task](#Google-Task)
* [CSS Task](#CSS-Task)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
The purpose of this lesson is to utilize HTML and CSS to develop web pages focused on aspects of each.  

#### HTML Task
The purpose of this exercise is to utilize various components of HTML.  
1. Create an HTML document named "index.html".
2. The page should contain
    * paragraphs
    * headings
    * unordered list
    * ordered list
    * at least two div & span elements
    * at least four block and inline elements
    * images at appropriate locations in the HTML file and should be clickable,i.e.,when you click 
      the image, it should redirect you to the location of the image in a new tab
    * any relevant video/YouTube video. The video should have controls like play, pause, etc.

#### Google Task
The purpose of this exercise is to utilize components of CSS.  
1. Download the Source Code and run the starter code given in the'Inclass'folder with WebStorm
2. As shown in the ImageI, add the notifications icon and your image in the corner of the page
   and the recently opened tabs below the search bars of Google.

![Google Page](https://raw.githubusercontent.com/JAWolfe04/Web_Mobile_Summer_2020/master/Web/Web_Lesson2/Sources/GoogleTask/ToDo.png)
Image I: Google page with user details

#### CSS Task
The purpose of this exercise is to utilize both HTML and CSS to design a color grid.
* As shown in the Image II, create a 'cube-shaped color grid' using HTML &lt;div&gt;, &lt;span&gt; elements and CSS elements.
    * Each color grid should be 70 × 70
    * The cube should be center-aligned
    * No mandatory of colors (you can choose colors of your like)

![Color Grid](https://raw.githubusercontent.com/JAWolfe04/Web_Mobile_Summer_2020/master/Web/Web_Lesson2/Sources/HTMLTask/Color_Grid.png)
Image II: cube-shaped color grid

# HTML Task
[HTML Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Sources/HTMLTask/index.html)  

The first part of this exercise requires the use of paragraphs. The following is a single instance of a use of a paragraph. For all remaining requirements that are performed multiple times, only a single occurrence will be shown and the complete source code is provided to review all occurrences. This web page contains 3 paragraph elements.  

```HTML
<p>The purpose of this <span class="exercise">exercise</span> is to utilize various components of HTML.</p>
```

The next requirement is headings of which there are 4 in this web page.  

```HTML
<h1>CSS Task</h1>
```

Next, we are to use ordered and unordered lists. There are 2 ordered lists with 4 items total and 3 unordered lists
with a total of 12 items total.  

```HTML
<ol>
    <li>Create an HTML document named "index.html".</li>
    <li>
        The page should contain
    </li>
    <ul>
       <li>paragraphs</li>
       <li>Headings</li>
       <li>unordered list</li>
       <li>ordered list</li>
       <li>at least two div & span elements</li>
       <li>at least four block and inline elements</li>
       <li>images at appropriate locations in the HTML file and should be
           clickable,i.e.,when you click the image, it should redirect you to the
           location of the image in a new tab</li>
       <li>any relevant video/YouTube video. The video should have controls
           like play, pause, etc.</li>
    </ul>
</ol>
```

Next, there are 3 div elements and 3 span elements in this page that can be used by CSS to modify the appearance but is not done in this page as it was not needed.

```HTML
<div class="html_task">
.
.
.
</div>
```

```HTML
<span class="exercise">exercise</span>
```

Then we are required to use at least 4 block and inline elements where in this page there are several paragraphs, lists, and divs for block elements and several span and strong elements for inline elements. Many of the elements have already been shown so only the the strong element will be shown.

```HTML
<li>As shown in the Image II, create a 'cube-shaped color grid' using HTML <strong>&lt;div&gt;</strong>,
    <strong>&lt;span&gt;</strong> elements and CSS elements</li>
```

Next, there are 2 images in this page within <figure> to allow for easier captions and open a new tab to the source of the image when clicked.

```HTML
<figure>
    <a href="https://raw.githubusercontent.com/JAWolfe04/Web_Mobile_Summer_2020/master/Web/Web_Lesson2/Sources/GoogleTask/ToDo.png" target="_blank">
    <img src="https://raw.githubusercontent.com/JAWolfe04/Web_Mobile_Summer_2020/master/Web/Web_Lesson2/Sources/HTMLTask/Google_Task.png" alt="Google page"></a>
    <figcaption>Image I: Google page with user details</figcaption>
</figure>
```

The last requirement is to embed a video with controls, thus a youtube video was embedded with <iframe>.

```HTML
<iframe  width="854" height="480" src="https://www.youtube.com/embed/lkithnm0iv8"
         allowfullscreen="allowfullscreen"
         mozallowfullscreen="mozallowfullscreen"
         msallowfullscreen="msallowfullscreen"
         oallowfullscreen="oallowfullscreen"
         webkitallowfullscreen="webkitallowfullscreen">
    This browser is not supported for this video.
</iframe>
```
The result of the HTML section looks like:  
![HTML Section](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Documentation/HTML_Task.png)  

The result of the Google Page section looks like:  
![Google Section](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Documentation/Google_Task.png)  

The result of the CSS section looks like:  
![CSS Section](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Documentation/CSS_Task.png)  

The result of the video section looks like:  

![Video Section](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Documentation/Video.png)

# Google Task
[Html Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Sources/GoogleTask/index.html)  
[CSS Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Sources/GoogleTask/style.css)  

This exercise utilize many different icons that are stored on a spritesheet so that it can reduce the amount of server requests rather than having to request a different image for each icon.  

![Icons Spritesheet](https://raw.githubusercontent.com/JAWolfe04/Web_Mobile_Summer_2020/master/Web/Web_Lesson2/Sources/GoogleTask/Icons.png)  

The first part of this exercise is to replace the sign in button with a notification bell and user icon:  

```HTML
<li><button id="sign-in"><a href="#" id="sign-in-text">Sign in</a></button></li>
```
Is replaced with:  

```HTML
<li><a href="#"><div id="notification-icon" class="nav-bar-opacity"></div></a></li>
<li><a href="#"><div id="user-icon" class="nav-bar-opacity"></div></a></li>
```
And the CSS for these buttons are:
```CSS
#notification-icon {
  background-image: url("Icons.png");
  width: 30px;
  height: 30px;
  background-position: 0px 0px;
  background-size: 381px 318px;
}

#user-icon {
  background-image: url("Icons.png");
  width: 30px;
  height: 30px;
  background-position: -30px 0px;
  background-size: 381px 318px;
}
```

Then the "Google Search" and "I'm Feeling Lucky" buttons:  

```HTML
<div class="buttons">
    <button name="Google-Search"><p>Google Search</p></button>
    <button name="Feeling-Lucky"><p>I'm Feeling Lucky</p></button>
</div>
```
Are replaced with:  

```HTML
<div class="previous_tabs">
    <a href="#"><div id="previous_1"></div></a>
    <a href="#"><div id="previous_2"></div></a>
    <a href="#"><div id="previous_3"></div></a>
    <a href="#"><div id="previous_4"></div></a>
    <a href="#"><div id="previous_5"></div></a>
    <a href="#"><div id="previous_6"></div></a>
    <a href="#"><div id="previous_7"></div></a>
    <a href="#"><div id="previous_8"></div></a>
</div>
```
The stylizing involved changing the width and height of the main-content class to allow all of the previous windows to fit in the element from:  
```CSS
.main-content {
  width: 450px;
  height: 250px;
}
```

And changed to:  

```CSS
.main-content {
  width: 600px;
  height: 300px;
}
```
The left align for the speech link was changed from:  
```CSS
#speech-link img {
  left: 388px;
}
```
And changed to:  

```CSS
#speech-link img {
  left: 550px;
}
```
Then the previous grid was defined:  

```CSS
.previous_tabs {
  margin-top: 25px;
  height: 250px;
  display: flex;
  flex-flow: row wrap;
  justify-content: space-around;
}
```
And each previous window element style was defined:  

```CSS
#previous_1 {
  background-image: url("Icons.png");
  width: 127px;
  height: 106px;
  background-position: -128px 0px;
  background-size: 381px 318px;
}
```
The final page looks like:  
![Google Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Documentation/Google_Page.png)

# CSS Task
[Html Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Sources/CSSTask/index.html)  
[CSS Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Sources/CSSTask/style.css)  

This exercise required making a centered 3x3 grid with each block being a different color and a small space between each block. To accomplish this there are 3 parts, centering a grid, creating a 3x3 grid and assigning colors to each block.  

For centering the grid:  

```HTML
<div class="color_grid_container">
.
.
.
</div>
```
Encapsulates the grid and the CSS provides the styling to center it:  

```CSS
.color_grid_container {
    display: flex;
    justify-content: center;
    align-items: center;
    /* Specify height to center vertically */
    height: 500px;
}
```
Next, the creation of the 3x3 grid involves:  

```HTML
<div class="color_grid">
.
.
.
</div>
```
Which encapsulates the span elements for each block and defines the grid in the stylesheet:  

```CSS
.color_grid {
    display: grid;
    /* Makes a 3x3 grid with each block being 70px x 70px */
    grid: 70px 70px 70px / 70px 70px 70px;
    /* Space between blocks works well at 5px */
    grid-gap: 5px;
}
```
Finally, each block is set with a span and an id:  

```HTML
<div class="color_grid_container">
    <!-- color_grid defines the grid of blocks defined in the stylesheet -->
    <div class="color_grid">
        <!-- 9 items to form a block grid with colors indicated in stylesheet -->
        <span id="block_1"></span>
        <span id="block_2"></span>
        <span id="block_3"></span>
        <span id="block_4"></span>
        <span id="block_5"></span>
        <span id="block_6"></span>
        <span id="block_7"></span>
        <span id="block_8"></span>
        <span id="block_9"></span>
    </div>
</div>
```
This is the entire section of the HTML for the grid and as it shows the 9 spans define the blocks and each are set in the stylesheet:  

```CSS
.color_grid > #block_1 {
    background-color: rgba(0, 0, 255, 1.0);
}
```
The final result looks like:  

![CSS Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson2/Documentation/CSS_Page.png)

# Issues
No issues were encountered during this lesson

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/ZCAjXXOKWXQ/0.jpg)](https://www.youtube.com/watch?v=ZCAjXXOKWXQ)

# References
1. [HTML <figcaption> Tag](https://www.w3schools.com/tags/tag_figcaption.asp)
2. [HTML YouTube Videos](https://www.w3schools.com/html/html_youtube.asp)
3. [YouTube iframe embed - full screen](https://stackoverflow.com/questions/27723423/youtube-iframe-embed-full-screen)