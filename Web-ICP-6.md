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

The project began already created as part of the class handout. The project already had Bootstrap installed. I created 2 components from the command line to perform the recipe and restaurant searches. I modified the routing module by adding the code below to handle these new components and remove the old:  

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

The first part of the recipe search consists of a header and input group of a textbox and button to accept a recipe. This part comprises the initial recipe page:  

```HTML
<div class="row">
  <div class="col">
    <h1 class="text-center">Search for a Recipe</h1>
    <div class="input-group mb-4">
      <input class="form-control" placeholder="Recipe name" type="text" [(ngModel)]="recipeValue" (keyup)="setRecipes()">
      <button (click)="getRecipes()" class="btn btn-primary" type="button">Search</button>
    </div>
  </div>
</div>
```

![Initial Recipe Search  Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Documentation/Recipe_search_initial.png)  

When the user types input into the recipe search, the text is sent to the recipe search textbox for the restaurant search. The typescript for the restaurant search is implemented the same as the recipe search. This code links an observable in a service to the variable that is bound to a textbox:  

search-recipe.component.ts
```Typescript
import { SearchServiceService } from '../services/search-service.service';

recipeValue: any;

constructor(private search_service: SearchServiceService) {}

ngOnInit() {
    this.search_service.currentRecipe.subscribe(recipe => this.recipeValue = recipe);
}

setRecipes() {
    this.search_service.setRecipe(this.recipeValue);
}
```

The service allows for the observable to pass along data changes between sibling components:  

search-service.service.ts
```Typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class SearchServiceService {
  private recipe = new BehaviorSubject<string>('');
  currentRecipe = this.recipe.asObservable();

  constructor() { }

  setRecipe(entry) {
    this.recipe.next(entry);
  }
}
```

When the user clicks the Search button, the getRecipes function is called to retrieve the recipes from the Edamam API:  

```Typescript
getRecipes() {
    if (this.recipeValue !== null) {
        this.http.get( 'https://api.edamam.com/search?q=' + this.recipeValue +
            '&app_id=0239d0f5' +
            '&app_key=715aa1fab9ecb1adc0b57f836b4d155d')
            .subscribe((data: any) => { this.recipeList = data.hits; });
    }
}
```

The recipeList is bound in the HTML to display the list of data:  

```HTML
<div class="row">
  <div class="col">
    <div *ngFor="let recipe of recipeList">
      <div class="card">
        <div class="card-body">
          <div class="row">
            <div class="col-sm-4">
              <a href="{{recipe.recipe.url}}">
                <img class="img-fluid thumbnail" src="{{recipe.recipe.image}}"/>
              </a>
            </div>
            <div class="col-sm-8">
              <a href="{{recipe.recipe.url}}" class="label">{{ recipe.recipe.label }}</a>
              <div>{{recipe.recipe.source}}</div>
              <div *ngIf="recipe.recipe.totalTime > 0">Total Time: {{recipe.recipe.totalTime}} minutes</div>

              <div>{{recipe.recipe.yield}} servings</div>
              <div>
                <span *ngIf="recipe.recipe.ingredients[0].text">Ingredients: {{recipe.recipe.ingredients[0].text}}</span>
                <span *ngFor="let ingredient of recipe.recipe.ingredients; index as i">
                  <span *ngIf="i != 0">, {{ingredient.text}}</span>
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```

![Recipe Search Results](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Documentation/Recipe_search_results.png)

# Restaurant Search
[Restaurant Search HTML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Sources/ICP6/src/app/search-restaurant/search-restaurant.component.html)  
[Restaurant Search Typescript](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Sources/ICP6/src/app/search-restaurant/search-restaurant.component.ts)  

Like the recipe search page, the restaurant search starts with a header and input group with 2 textboxes and a button to accept a recipe and location from the user:  

```HTML
<div class="row">
  <div class="col">
    <h1 class="text-center">Search for a Restaurant</h1>
    <div class="input-group mb-4">
      <input class="form-control" placeholder="Recipe name" type="text" [(ngModel)]="recipeValue" (keyup)="setRecipes()">
      <input class="form-control" placeholder="Place" type="text" [(ngModel)]="placeValue">
      <button (click)="getVenues()" class="btn btn-primary" type="button">Search</button>
    </div>
  </div>
</div>
```

![Initial Restaurant Search Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Documentation/Restaurant_search_initial.png)  

When the page is initialized, the location of the device is retrieved:  

```Typescript
ngOnInit() {
    window.navigator.geolocation.getCurrentPosition(
        position => {
            this.geolocationPosition = position;
            this.currentLat = position.coords.latitude;
            this.currentLong = position.coords.longitude;
    });
}
```

Once the user presses the Search button, the getVenues function retrieves a list of restaurants from the Foursquare Places API:  

```Typescript
getVenues() {
    if (this.placeValue != null && this.placeValue !== '' && this.recipeValue != null && this.recipeValue !== '') {
        this.http.get('https://api.foursquare.com/v2/venues/search?query=' + this.recipeValue +
            '&near=' + this.placeValue +
            '&limit=5' +
            '&client_id=3JP2T4W4MWPI5EWKSBGOVPAMDFSYF5B5JQPRR1QZPV0V3AB0' +
            '&client_secret=NTQLQRBVG30UQA1QHZ33WEHBJMD53Z32RXQ1PLRMHHTTFTSJ' +
            '&v=20200626')
            .subscribe((data: any) => { this.venueList = data.response.venues; });
    }
}
```

The venueList is bound in the HTML to display the list of data:  

```HTML
<div class="row">
  <div class="col">
    <div *ngFor="let venue of venueList">
      <div class="card">
        <div class="card-body">
          <h5 class="card-title">{{ venue.name }}</h5>
          <div class="row">
            <div class="col-md-10">
              <div class="venue_catagory" *ngFor="let category of venue.categories">
                {{category.shortName}}
              </div>
              <address>
                {{venue.location.formattedAddress[0]}}<br>
                {{venue.location.formattedAddress[1]}}<br>
                {{venue.location.formattedAddress[2]}}
              </address>
            </div>
            <div class="col-md-2">
              <a href="http://maps.google.com/maps?saddr={{currentLat}},{{currentLong}}
                    &daddr={{venue.location.formattedAddress[0]}},
                           {{venue.location.formattedAddress[1]}},
                           {{venue.location.formattedAddress[2]}}">
                <img src="../../assets/google.png" style="width: 30px; height: 30px;"></a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```

![Restaurant Search Results](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson6/Documentation/Restaurant_search_results.png)  

# Issues
No issues were encountered during this ICP

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/5pRU35WerS0/0.jpg)](https://www.youtube.com/watch?v=5pRU35WerS0)

# References
No references were used in this ICP