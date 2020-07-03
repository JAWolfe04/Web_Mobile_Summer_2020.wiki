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

# API

# List Books

# Create Book

# Book-Details

# Edit Book

# Issues
No issues were encountered during this ICP

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/MG9l_K9ZRPY/0.jpg)](https://www.youtube.com/watch?v=MG9l_K9ZRPY)

# References
No references were used during this ICP