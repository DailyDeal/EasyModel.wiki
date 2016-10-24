# Create a new model

```js
class Book extends EasyModel {
  model = {
    title: 'text',
    pages: 'number'
  }
  read() {
    console.log("Reading...")
  }
}
```

# Initialize a new book based on your new model.

```js
var book = new Book({
  title: 'Harry Potter',
  pages: 100
});
```

# Getter & Setter

```js
book.pages = 100
book.read();
```

# Meteor Collection Integration

```js
const Books = new Mongo.Collection('books');
Books.model(Book);
```