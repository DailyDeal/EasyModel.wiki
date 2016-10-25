# EasyModel
> EasyModel provides a simple interfaces to validate data against a set of rules, add helper and transform functions and handles data access on data providers.

The model contains information about the structure and validation of your data. In addiction you can provide helpers to to execute model based actions or return transformed data.

## Features

- [x] Rule-based model validation (absence, exclusion, format, type, presence, unique and custom)
- [x] Helpers / methods for quick actions or data transformations
- [x] Access and control of data storages via supported add-ons
- [x] Native ES6 class support with native getter and setters
- [ ] Data relations between objects

## Installation

```CoffeeScript
$ npm install easymodel 
```

## Basic Usage

The class of the model will extend the EasyModel base class. It provides the model definition and some optional helper functions.

```js
class Book extends EasyModel {
  model = {
    title: 'text',
    pages: 'number'
  }
  read() {
    console.log("Reading...");
  }
}
```

## Initialize a new object based on the model

```js
var book = new Book({
  title: 'Harry Potter',
  pages: 100
});
```

## Getter & Setter

```js
book.pages = 100
book.read();
```

## Meteor Collection Integration

```js
const Books = new Mongo.Collection('books');
Books.model(Book);
```