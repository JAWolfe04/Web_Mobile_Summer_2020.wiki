* [Introduction](#Introduction)
* [Project Configuration](#Project-Configuration)
* [Recipe Search](#Recipe-Search)
* [Restaurant Search](#Restaurant-Search)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
There is no limit on details and creativity. You can add as many details as you can and create an attractive and interactive web page. 
1. Create an application in Angular which displays nearby restaurants (Hint: Use Foursquare API)
2. Create an application in Angular which displays recipes (Hint: Use EDAMAM API)  

If possible, combine both the APIs in a single application. (Given starter code has both together. Change the UI if you are going to use this code)  
Note: You must use the Angular (not the AngularJS)

# Project Configuration
[App Routing Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Sources/ICP6/src/app/app-routing.module.ts)  
[App Component HTML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Sources/ICP6/src/app/app.component.html)  

The project began already created as part of the class handout. The project already had Bootstrap installed. I created 2 components from the command line to hold perform the recipe and restaurant searches. I then modified the routing module as shown below to handle these new components and remove the old:  

```Typescript
import { SearchRestaurantComponent } from './search-restaurant/search-restaurant.component';
import { SearchRecipeComponent } from './search-recipe/search-recipe.component';

const appRoutes: Routes = [
  { path: '', redirectTo: 'search-recipe', pathMatch: 'full' },
  { path: 'search-restaurant', component: SearchRestaurantComponent},
  { path: 'search-recipe', component: SearchRecipeComponent}
];
```

Next, I redesigned the navigation bar to only have a brand of "ICP 6" and links to each of the components I created:  

```Typescript
<nav class="navbar navbar-expand navbar-dark bg-dark">
  <a class="navbar-brand" href="#">ICP 6</a>
  <ul class="nav navbar-nav">
    <li class="nav-item"><a class="nav-link" routerLink="search-recipe">Recipe</a></li>
    <li class="nav-item"><a class="nav-link" routerLink="search-restaurant">Restaurant</a></li>
  </ul>
</nav>

<div class="container">
      <router-outlet></router-outlet>
</div>
```

# Recipe Search
[Recipe Search HTML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Sources/ICP6/src/app/search-recipe/search-recipe.component.html)  
[Recipe Search Typescript](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Sources/ICP6/src/app/search-recipe/search-recipe.component.ts)  
[Search Service Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Sources/ICP6/src/app/services/search-service.service.ts)  

![Initial Recipe Search  Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Documentation/Recipe_search_initial.png)
![Recipe Search Results](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Documentation/Recipe_search_results.png)

# Restaurant Search
[Restaurant Search HTML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Sources/ICP6/src/app/search-restaurant/search-restaurant.component.html)  
[Restaurant Search Typescript](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Sources/ICP6/src/app/search-restaurant/search-restaurant.component.ts)  

![Initial Restaurant Search Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Documentation/Restaurant_search_initial.png)
![Restaurant Search Results](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Documentation/Restaurant_search_results.png)

# Issues
No issues were encountered during this ICP

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/5pRU35WerS0/0.jpg)](https://www.youtube.com/watch?v=5pRU35WerS0)

# References
No references were used in this ICP