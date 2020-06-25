* [Introduction](#Introduction)
* [Site Setup](#Site-Setup)
* [To Do App](#To-Do-App)
* [Countdown Timer](#Countdown-Timer)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
There is no limit on details and creativity. You can add as many details as you can and create an attractive and interactive web page. The below images are only for reference. If possible, combine both the To-do and Countdown Timer in a single application.  

#### To Do List
Develop a basic to-do list application using Angular (not AngularJS) elements which are discussed and used in Use Case.  

![ToDo Example](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Documentation/ToDo_example.png)  

#### Countdown Timer
Develop a basic countdown timer application using Angular (not AngularJS) elements which are discussed and used in Use Case. The objective of Countdown Timer is to provide a continuously decrementingdisplay of the months, days, hours, minutes, and seconds to a user entered event.  

![Timer Example](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Documentation/Timer_example.png)  

# Site Setup
[Project Package JSON](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/package.json)  
[Angular Project Config File](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/angular.json)  
[Routing Module Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/src/app/app-routing.module.ts)  
[App HTML Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/src/app/app.component.html)  

The first step was to create a new project with the command in the terminal:  

```
ng new ICP5
```

After entering this command, I was asked to specify if routing should be added, which I chose "yes", and the styling, which I chose SCSS. Next, I wanted to add Bootstrap so I added it to the project with the following command:  

```
npm install --save bootstrap jquery
```

Then I needed to add the Bootstrap styling to the Angular.json for it to be applied to the project:  
```
"architect": {
  "build": {
    "styles": [
      "src/styles.css", 
        "node_modules/bootstrap/dist/css/bootstrap.min.css"
      ],
      "scripts": [
        "node_modules/jquery/dist/jquery.min.js",
        "node_modules/bootstrap/dist/js/bootstrap.min.js"
      ]
    },
}
```

Next, I created the Todo and Timer components to create a To Do List page and Countdown Clock page, respectively.  

```
ng generate component todo
ng generate component timer
```

Then I added the following code to the routing module to provide page routing for the To Do List and Countdown Clock:
```Typescript
import { TimerComponent } from './timer/timer.component';
import { TodoComponent } from './todo/todo.component';

const routes: Routes = [
  {
    path: 'todo',
    component: TodoComponent
  },
  {
    path: 'timer',
    component: TimerComponent
  },
  {
    path: '',
    redirectTo: '/todo',
    pathMatch: 'full' }
];
```

Last for the setup, I added code to the App component to create a navbar that uses the routing that I just created:  
```HTML
<nav class="navbar navbar-expand bg-dark navbar-dark">
  <a class="navbar-brand" href="#">ICP 5</a>
  <ul class="nav navbar-nav" routerLinkActive="active">
    <li class="nav-item"><a class="nav-link" routerLink="todo">Todo</a></li>
    <li class="nav-item"><a class="nav-link" routerLink="timer">Timer</a></li>
  </ul>
</nav>

<router-outlet></router-outlet>
```

# To Do App
[Todo HTML Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/src/app/todo/todo.component.html)  
[Todo TS Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/src/app/todo/todo.component.ts)  
[Todo SCSS Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/src/app/todo/todo.component.scss)  

The first page of the site is the To Do List and the following screenshot shows the initial display with a textbox and button for the user to input a task:  

![Initial ToDo Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Documentation/Todo_start.png)  

After the user clicks the submit button, the task is added to the list and another items can be added by entering a new task in the textbox and pressing submit again. The following screenshot shows a list with several items added:  

![Items Added To List](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Documentation/Todo_items_added.png)  

The user can click on an item to mark it as completed as show in the following screenshot where completed items are green and crossed-through:  

![Items Completed](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Documentation/Todo_items_completed.png)  

Lastly, items can be removed from the list by clicking the trash text as shown in the following screenshot where "Vaccum house" has been removed:  

![Items Removed](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Documentation/Todo_items_trashed.png)  

# Countdown Timer
[Timer HTML Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/src/app/timer/timer.component.html)  
[Timer TS Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/src/app/timer/timer.component.ts)  
[Timer SCSS Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Sources/ICP5/src/app/timer/timer.component.scss)  

The initial timer page is shown below with a textbox and button for the user to enter a time and date:  

![Initial Timer Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Documentation/Timer_Start.png)  

When the user clicks on the textbox, the user can either manually enter in the date or use the popup calendar and clock to select a time and date:  

![Select Time and Date](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Documentation/Timer_Select.png)  

After the submit button is clicked, the countdown clock is displayed with the time between now and the date displayed as well as displaying the target date:  

![Countdown Running](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson5/Documentation/Timer_Running.png)  

# Issues
* Unclear how the To Do list is intended to function. I designed it to how it might work best.
* Styling was very difficult to implement, even things like changing the background was not well documented.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/QkwU7roceso/0.jpg)](https://www.youtube.com/watch?v=QkwU7roceso)

# References
1. [Styling An Angular 10 Example App with Bootstrap 4](https://www.techiediaries.com/angular/style-angular-10-example-bootstrap-4/)
2. [Bootstrap 4 Navigation Bar](https://www.w3schools.com/bootstrap4/bootstrap_navbar.asp)