* [Introduction](#Introduction)
* [Hover Image](#Hover-Image)
* [Github User Finder](#Github-User-Finder)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
The purpose of this ICP is to learn and utilize JQuery and AJAX.

#### Hover Image
Code Reference: https://codepen.io/saisrinarne/pen/RwbZdyy  

Look at the Image I and Image II for reference. When the user mouse hovers on the image, it should change the background of the empty frame with relevant images and text. For example, when the mouse hovered on the first image in Image I, it should change the contents (both background-image and text) of the empty frame, as shown in Image II.
Note: We have provided basic (HTML and CSS) code, you need to write JavaScript code  

![Image I](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Documentation/Hover_1.png)  
Image I  

![Image II](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Documentation/Hover_2.png)  
Image II  

#### Github User Finder
Create an app which makes the call to the GitHub API (https://api.github.com/) and displays the following user's account details when any user searched by username  
* Name of the user
* The ID of the user
* Profile picture
* Link to the user's account  
	
Note: There is no limit on details and creativity. You can add as many details as you can and create an attractive and interactive web page.

# Hover Image
[HTML Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Sources/Hover_Image/hover.html)  
[Javascript Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Sources/Hover_Image/hover.js)  
[CSS Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Sources/Hover_Image/hover.css)  

This was a simple task to complete. Only 4 lines of code were needed to the meet the requirements. The first 2 lines were part of the upDate function. The first changes the background image of the element with the id "image" to the source of the image that is being hovered over. The second line changes the text of the "image" element to the alternative text of the hovered image.  

```Javascript
function upDate(previewPic) {
    $("#image").css('background-image', 'url(' + previewPic.src + ')');
    $("#image").text(previewPic.alt);
}
```

The last 2 lines of code are in the unDo function with the first line change in the "image" element back to black and effectively removing the image and the other resets the text to the original "Hover over an image below to display here." message.  

```Javascript
function unDo() {
    $("#image").css('background-image', '');
    $("#image").text('Hover over an image below to display here.');
}
```

The following screenshots are from the resulting page:  
![No Hovering ](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Documentation/Hover_1.png)  

![Hover Over Image 1](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Documentation/Hover_2.png)  

![Hover Over Image 2](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Documentation/Hover_3.png)  

![Hover Over Image 3](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Documentation/Hover_4.png)  

# Github User Finder

![Initial Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Documentation/Github_Finder_1.png)  

![Search Results](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Documentation/Github_Finder_2.png)  

# Issues
Github API rate limiting was an issue but I was able to link my account and increase the rate to 5k per hour

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/ZzYsT3z8k8I/0.jpg)](https://www.youtube.com/watch?v=ZzYsT3z8k8I)

# References
1. [GitHub API v3 | GitHub Developer Guide](https://developer.github.com/v3/)
2. [Input group](https://getbootstrap.com/docs/4.0/components/input-group/)
3. [jQuery.get() | jQuery API Documentation](https://api.jquery.com/jQuery.get/)
4. [.empty() | jQuery API Documentation](https://api.jquery.com/empty/)
5. [Pagination](https://getbootstrap.com/docs/4.0/components/pagination/)