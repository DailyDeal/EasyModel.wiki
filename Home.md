# EasyModel
> EasyModel provides a simple interfaces to validate data against a set of rules, add helper and transform functions and handles data access on data providers.

A model on classes does not only provide some better understanding of data, it also protects data integrity and handles errors. The model contains information about the structure and validation of data. In addition it can provide helpers to to execute model based actions or return transformed data.

It's possible to generate fully functional forms to create or update data based on the model with [EasyForm](/DailyDeal/EasyForm).

## Features

- [ ] Rule-based model validation (absence, exclusion, format, type, presence, unique and custom)
- [ ] Helpers / methods for quick actions or data transformations
- [ ] Access and control of data storages via supported add-ons
- [ ] Native ES6 class support with native getter and setters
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

## Validation

Every property of a model has its own validation mechanisms, that gets executed when data is written to the object. The following rule-based model validations are available on EasyModel:

- **Pattern:** `RegEx`<br/>
  Validate inserted data against a provided Regular Expression, similar to the HTML5 `pattern` property.
- **Length:** `Number`<br/>
  The provided data for this field might not extend the given length in characters.
- **Type:** `String`<br/>
  EasyModel provides an amazing set of predefined types for easy handling of data like phone numbers, creditcards, email addresses, numbers or default strings. There is a full [list of supported types](#).
- **Required:** `Boolean`<br/>
  By setting this option to `true` this property will be required to create or update an object with this model.
- **Validator:** `Function`<br/>
  The validator function gets executed at the end of all other validations. Based on its return value it decides if the validation succeeds.

### Simple Type-Based Validation

```js
{
  title: 'text',
  pages: 'numbers'
}
```

### Extended Validation
```js
{
  title: {
    type: 'text',
    validator: function(value) { return true; },
    required: true,
    length: 200
  },
  pages: {
    type: 'number',
    pattern: /\d*/
    required: true
  }
}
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