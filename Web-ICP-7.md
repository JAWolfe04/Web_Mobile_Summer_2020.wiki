* [Introduction](#Introduction)
* [Database](#Database)
* [Project Configuration](#Project-Configuration)
* [API](#API)
* [List Books](#List-Books)
* [Create Book](#Create-Book)
* [Book Details](#Book-Details)
* [Edit Book](#Edit-Book)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction

Instructions to execute Source Code: LibraryManagementSystem  
Step 1: Start the Mongo Server(Refer Installation PPT)  
Step 2: Install node modules (command: 'npm install')  
Step 3: Start node server (command: 'npm run start')  
Step 4: Navigate to localhost (http://localhost:3000/) to display and interact with the application  

In the above use case, implement update and delete functionality (user should able to update the book details and delete the book from the database)  
Note: Change the UI if you are going to use the given code  

# Database
[Web Server Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/Server/server.js)  

The database used in this project was a local instance of MongoDB. It was setup as instructed in the class presentation and communicated only with a web server. The connection string for the database was stored in a Config.js and used by the web server. The web server used the Mongoose library to interface with the database. The first step of working with the database was to establish a connection:  

```javascript
const config = require('./config.js');
var mongoose = require('mongoose');

mongoose.connect(config.collection, { useNewUrlParser: true, useUnifiedTopology: true, useFindAndModify: false })
    .then(() => console.log('connection successful'))
    .catch((err) => console.error(err));
``` 

Next, I needed to create a schema model to interact with the database:  
```javascript
var BookSchema = new mongoose.Schema({
    isbn: String,
    title: String,
    author: String,
    description: String,
    published_year: String,
    publisher: String,
    updated_date: {type: Date, default: Date.now},
});

const Book = mongoose.model('Books', BookSchema);
```

Finally, I could retrieve, add, edit and delete books from the database:  
```javascript
Book.find(function (err, products) {
    if (err) return next(err);
     res.json(products);
});

Book.findById(req.params.id, function (err, post) {
    if (err) return next(err);
    res.json(post);
});

Book.create(req.body, function (err, post) {
    if (err) return next(err);
    res.json(post);
});

const book = {
    isbn: req.body.isbn,
    title: req.body.title,
    author: req.body.author,
    description: req.body.description,
    published_year: req.body.published_year,
    publisher: req.body.publisher,
    updated_date: Date.now(),
};
Book.findByIdAndUpdate(req.params.id, book, function (err, post){
    if (err) return next(err);
    res.json(post);
});

Book.findByIdAndDelete(req.params.id, function (err, post){
    if (err) return next(err);
    res.json(post);
});
```

The following is the database with 2 entries:  
![MongoDB](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Documentation/MongoDB.png)

# Project Configuration
[App Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/app.component.html)  
[Routing Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/app-routing.module.ts)  

The app used Bootstrap for all of the formatting. The main app files that were changed from their defaults were the app.component.html and app-routing.module.ts. The app.component.html consists of only the router outlet wrapped in a Bootstrap container.  

```html
<div class="container">
  <router-outlet></router-outlet>
</div>
```

In the routing modules, 4 component pages were added to the routing:  

```typescript
import { BookEditComponent } from './book-edit/book-edit.component';
import { BookDetailComponent } from './book-detail/book-detail.component';
import { BookCreateComponent } from './book-create/book-create.component';
import { BookComponent } from './book/book.component';

const routes: Routes = [
  {
    path: 'books',
    component: BookComponent,
    data: { title: 'Book List' }
  },
  {
    path: 'book-details/:id',
    component: BookDetailComponent,
    data: { title: 'Book Details' }
  },
  {
    path: 'book-create',
    component: BookCreateComponent,
    data: { title: 'Create Book' }
  },
  {
    path: 'book-edit/:id',
    component: BookEditComponent,
    data: { title: 'Edit Book' }
  },
  { path: '',
    redirectTo: '/books',
    pathMatch: 'full'
  }
];
```

# API
[API Service Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/services/api.service.ts)  
[Web Server Code](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/Server/server.js)  

The application used a service to provide an API to the components and connect to a web server that then routes to the MongoDB database. From the front-end the API would send either a get, post or delete request to the web server to modify the book data in the database:  

```typescript
getBooks(): Observable<any> {
  return this.http.get(`${environment.serverURL}/getBooks`);
}

getBook(id: string): Observable<any> {
  return this.http.get(`${environment.serverURL}/getBook/${id}`);
}

createBook(data) {
  this.http.post(`${environment.serverURL}/createBook`, data).subscribe((res: any) => {
    this.router.navigate(['/book-details', res._id]);
  });
}

updateBook(id: string, data) {
  this.http.put(`${environment.serverURL}/updateBook/${id}`, data).subscribe((res: any) => {
    this.router.navigate(['/book-details', res._id]);
  });
}

deleteBook(id: string) {
  console.log(id);
  this.http.delete(`${environment.serverURL}/deleteBook/${id}`)
    .subscribe(() => { this.router.navigate(['/books']); });
}
```

On the web server the requests were recieved with:

```javascript
const express = require('express');
const cors = require('cors');
const  bodyParser  =  require('body-parser');

const app = express();
const  router  =  express.Router();
app.use(cors());

router.use(bodyParser.urlencoded({ extended:  false }));
router.use(bodyParser.json());

// Message from pinging server
router.get('/', (req, res) => {
    res.status(200).send('This is an authentication server');
});

// Creates listener for http requests
app.use(router);
const  port  =  process.env.PORT  ||  3000;
app.listen(port, () => {
    console.log('Server listening at http://localhost:'  +  port);
});

router.get('/getBooks', (req, res, next) => {
...
});

router.get('/getBook/:id', (req, res, next) => {
...
});

router.post('/createBook', (req, res, next) => {
...
});

router.put('/updateBook/:id', (req, res, next) => {
...
});

router.delete('/deleteBook/:id', (req, res, next) => {
...
});
```

# List Books
[Book List HTML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/book/book.component.html)  
[Book List Typescript](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/book/book.component.ts)  

The main page of the app list the books in the database. The page consists of a button linking to the page to create a new book entry and a table of book entries with each ISBN, Title and Author and clicking on an entry will navigate to that book entry's details page.

```html
<div class="row my-3">
  <div class="col">
    <button type="button" class="btn btn-primary" routerLink="/book-create">Add Book</button>
  </div>
</div>
<div class="row">
  <div class="col">
    <table class="table table-striped">
      <thead>
        <tr>
          <th>ISBN</th><th>Title</th><th>Author</th>
        </tr>
      </thead>
      <tbody>
      <tr *ngFor="let book of books" routerLink="/book-details/{{book._id}}">
        <td>{{book.isbn}}</td>
        <td>{{book.title}}</td>
        <td>{{book.author}}</td>
      </tr>
      </tbody>
    </table>
</div>
</div>
```

The only added code to the typescript is a call to a method in the API to retrieve the book entries from the database when the page loads:

```typescript
books: any;

constructor(private api: ApiService) { }

ngOnInit(): void {
  this.api.getBooks()
    .subscribe(res => {
      this.books = res;
    }, err => {
      console.log(err);
    });
}
```

The following is the book list with 2 books in the database:  
![Book List Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Documentation/BookList.png)

# Create Book
[Create Book HTML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/book-create/book-create.component.html)  
[Create Book Typescript](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/book-create/book-create.component.ts)  

The Create Book page consists of a form allowing the user to submit a new book with the ISBN, Title, Author, Description, Publisher and Published Year. This page also contains a button to return to the Book List:  

```html
<div class="row">
  <div class="col">
    <button type="button" class="btn btn-primary my-3" routerLink="/books">Book List</button>
    <form [formGroup]="bookForm" (ngSubmit)="onFormSubmit(bookForm.value)">
      <div class="form-group">
        <label for="isbn">ISBN</label>
        <input type="text" class="form-control" placeholder="ISBN" id="isbn"
               formControlName="isbn">
      </div>
      <div class="form-group">
        <label for="title">Title</label>
        <input type="text" class="form-control" placeholder="Title" id="title"
               formControlName="title">
      </div>
      <div class="form-group">
        <label for="author">Author</label>
        <input type="text" class="form-control" placeholder="Author" id="author"
               formControlName="author">
      </div>
      <div class="form-group">
        <label for="description">Description</label>
        <input type="text" class="form-control" placeholder="Description" id="description"
               formControlName="description">
      </div>
      <div class="form-group">
        <label for="publisher">Publisher</label>
        <input type="text" class="form-control" placeholder="Publisher" id="publisher"
               formControlName="publisher">
      </div>
      <div class="form-group">
        <label for="published_year">Published Year</label>
        <input type="text" class="form-control" placeholder="Published Year" id="published_year"
               formControlName="published_year">
      </div>
      <button type="submit" class="btn btn-primary">Save</button>
    </form>
  </div>
</div>
```

The typescript initializes the form and validates entries the user has made. In addition, it has a method to submit the new book through the API.  

```typescript
bookForm: FormGroup;
isbn = '';
title = '';
description = '';
author = '';
publisher = '';
published_year = '';

constructor(private router: Router, private api: ApiService, private formBuilder: FormBuilder) { }

ngOnInit(): void {
  this.bookForm = this.formBuilder.group({
    isbn: [null, Validators.required],
    title: [null, Validators.required],
    description: [null, Validators.required],
    author: [null, Validators.required],
    publisher: [null, Validators.required],
    published_year: [null, Validators.required]
  });
}

onFormSubmit(form: NgForm) {
  this.api.createBook(form);
}
```

The following is the Create Book page:  
![Create Book Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Documentation/CreateBook.png)

# Book Details
[Book Details HTML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/book-detail/book-detail.component.html)  
[Book Details Typescript](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/book-detail/book-detail.component.ts)  

The Book Details page displays the information about the book and has buttons allowing the user to navigate to the Edit Book page and a delete button allowing the user to delete the book from the database. The page also has a button navigating back to the Book List:  

```HTML
<div class="row">
  <div class="col">
    <button type="button" class="btn btn-primary my-3" routerLink="/books">Book List</button>
    <div class="card" *ngIf="book !== undefined">
      <div class="card-header">
        <h2>{{book.title}}</h2>
        <p class="card-subtitle">{{book.description}}</p>
      </div>
      <div class="card-body">
        <dl>
          <dt>ISBN:</dt>
          <dd>{{book.isbn}}</dd>
          <dt>Author:</dt>
          <dd>{{book.author}}</dd>
          <dt>Publisher:</dt>
          <dd>{{book.publisher}}</dd>
          <dt>Publish Year:</dt>
          <dd>{{book.published_year}}</dd>
          <dt>Update Date:</dt>
          <dd>{{book.updated_date | date}}</dd>
        </dl>
        <button type="button" class="btn btn-primary" routerLink="/book-edit/{{book._id}}">Edit</button>
        <button type="button" class="btn btn-warn" (click)="deleteBook(book._id)">Delete</button>
      </div>
    </div>
  </div>
</div>
```

The typescript loads the book data when the page loads and contains a method to delete the book if the user clicks delete.  

```Typescript
book: any;

constructor(private route: ActivatedRoute, private api: ApiService) { }

ngOnInit(): void {
  this.api.getBook(this.route.snapshot.params.id)
    .subscribe(data => {
      this.book = data;
  });
}

deleteBook(id) {
  this.api.deleteBook(id);
}
```

The following is the Book Details page:  
![Book Details Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Documentation/BookDetails.png)

# Edit Book
[Edit Book HTML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/book-edit/book-edit.component.html)  
[Edit Book Typescript](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Sources/App/src/app/book-edit/book-edit.component.ts)  

Finally, the Edit Book page consists of a form with data entered into the fields from the database allowing the user to change the fields and submit the changes. In addition, there is a button allowing the user to return to the Book List page.

```HTML
<div class="row">
  <div class="col">
    <button type="button" class="btn btn-primary my-3" routerLink="/books">Book List</button>
    <form [formGroup]="bookForm" (ngSubmit)="onFormSubmit(bookForm.value)">
      <div class="form-group">
        <label for="isbn">ISBN</label>
        <input type="text" class="form-control" placeholder="ISBN" id="isbn"
               formControlName="isbn">
      </div>
      <div class="form-group">
        <label for="title">Title</label>
        <input type="text" class="form-control" placeholder="Title" id="title"
               formControlName="title">
      </div>
      <div class="form-group">
        <label for="author">Author</label>
        <input type="text" class="form-control" placeholder="Author" id="author"
               formControlName="author">
      </div>
      <div class="form-group">
        <label for="description">Description</label>
        <input type="text" class="form-control" placeholder="Description" id="description"
               formControlName="description">
      </div>
      <div class="form-group">
        <label for="publisher">Publisher</label>
        <input type="text" class="form-control" placeholder="Publisher" id="publisher"
               formControlName="publisher">
      </div>
      <div class="form-group">
        <label for="published_year">Published Year</label>
        <input type="text" class="form-control" placeholder="Published Year" id="published_year"
               formControlName="published_year">
      </div>
      <button type="submit" class="btn btn-primary">Save</button>
    </form>
  </div>
</div>
```

The typescript initializes the form, applies the form validation then sets each value from the data for the book from the database. It also contains a method to allow the submission of the edited data.  

```Typescript
bookForm: FormGroup;
isbn = '';
title = '';
description = '';
author = '';
publisher = '';
published_year = '';

constructor(private route: ActivatedRoute, private api: ApiService, private formBuilder: FormBuilder) { }

ngOnInit(): void {
  this.bookForm = this.formBuilder.group({
    isbn: [null, Validators.required],
    title: [null, Validators.required],
    description: [null, Validators.required],
    author: [null, Validators.required],
    publisher: [null, Validators.required],
    published_year: [null, Validators.required]
  });
  this.getBook(this.route.snapshot.params.id);
}

onFormSubmit(form: NgForm) {
  this.api.updateBook(this.route.snapshot.params.id, form);
}

getBook(id) {
  this.api.getBook(id).subscribe(data => {
    this.bookForm.setValue({
      isbn: data.isbn,
      title: data.title,
      description: data.description,
      author: data.author,
      publisher: data.publisher,
      published_year: data.published_year
    });
  });
}
```

The following is the Edit Book page:  
![Edit Book Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Web/Web_Lesson7/Documentation/EditBook.png)

# Issues
No issues were encountered during this ICP

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/MG9l_K9ZRPY/0.jpg)](https://www.youtube.com/watch?v=MG9l_K9ZRPY)

# References
No references were used during this ICP