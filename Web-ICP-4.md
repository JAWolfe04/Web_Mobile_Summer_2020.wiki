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
[HTML Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Sources/Github_Finder/index.html)  
[Javascript Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Sources/Github_Finder/scripts.js)  
[CSS Source Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Sources/Github_Finder/style.css)  

The first part of this task was to develop an HTML interface for the user to input a search. I opted for a textbox with a search button using Bootstraps input grouping to give it a nice appearence. Then I added a divider that the Javascript could use to post the results of the search.  

```HTML
<div class="input-group">
    <input type="text" class="form-control" id="username" placeholder="Enter a github username">
    <div class="input-group-append">
        <button class="btn btn-outline-secondary" id="search_button">Search</button>
    </div>
</div>

<div id="results"></div>
```

The vast majority of the code was in the Javascript. After checking that the document has been loaded, I created 5 variables to track the number of users to display per page(rows), the current page number(page), the current search query(query), the beginning page of the current pagination block(paging_start) and the number of pages in the pagination block(paging_size). Next, I added a click event to the search button which would initialize the search results page and begin the search.  

```Javascript
$("#search_button").click(function(){
    query = $("#username").val();
    page = 1;
    paging_start = 1;
    searchUsers();
});
```

Then I ran the query through a Github API search to find all of the users that match the query. If the search failed, a message was posted to the screen otherwise it passed on the returned data to the processData function.  

```Javascript
function searchUsers(){
    $.get({url: "https://api.github.com/search/users?q=" + query + "&page=" + page + "&per_page=" + rows,
            type: "GET",
            headers: { "Authorization": "token #################################" }})
    .done(processData)
    .fail(function() { $("#results").text("Failed Request"); });
};
```

The remainder of the Javascript is in the processData with much of it handling formatting of the display. The first feature shows the total number of users that match the query.  

```Javascript
total_users_col.innerText = data.total_count.toLocaleString() + " users";
```

The next feature shows the results for each user. The results shown include the login name, username, avatar, user id, bio, location and blog url.  

```Javascript
avatar.src = item.avatar_url;
...
login.href = item.html_url;
...
login.innerText = item.login;
...
username.innerText = "- " + data.name;
...
id.innerText = "- " + item.id;
...
bio.innerText = data.bio;
...
location.innerText = data.location;
...
blog.innerText = data.blog;
```

Some of the information was not contained within the search results, thus a search for each user need to be done to info like the username, bio, location and blog.  

```Javascript
$.get({url: "https://api.github.com/users/" + item.login,
        type: "GET",
        headers: { "Authorization": "token ###############################" }})
    .done(function(data){
        ...
});
```

The last feature was the pagination that allowed for the display of the info of only 5 users per pageand the selection of a page within 5 page blocks.  

```Javascript
let paging = document.createElement("ul");
paging.className = "pagination justify-content-center";

for(let i = paging_start; i < paging_start + paging_size; ++i) {
    let page_item = document.createElement("li");
    let page_link = document.createElement("a");
    page_item.className = "page-item";
    page_link.className = "page-link";
    page_link.href = "#";
    page_link.innerText = i.toString();
    if(i === page) {
        page_item.className = "page-item active";
    }
    else if((i - 1) * rows > data.total_count) {
        page_item.className = "page-item disabled";
    } else {
        page_link.onclick = function(){
            page = i;
            searchUsers();
        };
    }
    page_item.append(page_link);
    paging.append(page_item);
}

$("#results").append(paging);
```

The pagination has previous and next buttons to allow for cycling in 5 block jumps.  

```Javascript
let prev_item = document.createElement("li");
let prev_link = document.createElement("a");
prev_item.className = "page-item";
prev_link.className = "page-link";
prev_link.href = "#";
prev_link.innerText = "Previous";
if(paging_start < 6) {
    prev_item.className = "page-item disabled";
}
prev_link.onclick = function(){
    page = paging_start - 1;
    paging_start -= paging_size;
    searchUsers();
};
prev_item.append(prev_link);
paging.append(prev_item);

let next_item = document.createElement("li");
let next_link = document.createElement("a");
next_item.className = "page-item";
next_link.className = "page-link";
next_link.href = "#";
next_link.innerText = "Next";
if((paging_start + paging_size - 1) * rows >= data.total_count) {
    next_item.className = "page-item disabled";
}
next_link.onclick = function(){
    page = paging_start + paging_size;
    paging_start += paging_size;
    searchUsers();
};
next_item.append(next_link);
paging.append(next_item);
```

The following screenshot shows the page after loading:  

![Initial Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson4/Documentation/Github_Finder_1.png)  

The following screenshot shows the page after it has presented the search result of "angular":  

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