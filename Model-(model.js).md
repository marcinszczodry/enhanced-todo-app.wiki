Model component represents a task (todo item) and all actions/functions to be performed on it. It does not impact the view, but just the memory (requires a storage that uses Store.js).

## Creating a Model
Creates a new Model instance and hooks up the storage.

### Arguments
Takes 1 argument:
1. (required) *storage*: _OBJECT_ - A reference to the client side storage class

### Example
`
this.model = new app.Model(this.storage);
`

## Creating a todo item
Creates a new todo model.

### Arguments
Takes 2 arguments:
1. (required) *title*: _STRING_ - The title of the task
2. (required) *callback*: _FUNCTION_ - The callback to fire after the model is created

### Example
```
this.model.create('Task name', function () {
    console.log('Callback after ');
});
```

## Get todo item(s)
Finds and returns a model in storage. If no query is given it'll simply
return everything. If you pass in a string or number it'll look that up as
the ID of the model to find. Lastly, you can pass it an object to match
against.

### Arguments
Takes 2 arguments:
1. (required) *query*: _STRING | NUMBER | OBJECT_ - A query to match models against
2. (required) *callback*: _FUNCTION_ - The callback to fire after the model is found

### Example
```
model.read(1, func); // Will find the model with an ID of 1
model.read('1'); // Same as above
//Below will find a model with foo equalling bar and hello equalling world.
model.read({ foo: 'bar', hello: 'world' });
```

## Update todo item
Updates a model by giving it an ID, data to update, and a callback to fire the update is complete.

### Arguments
Takes 3 arguments:
1. (required) *id*: _NUMBER_ - The id of the model to update
2. (required) *data*: _OBJECT_ - The properties to update and their new value
3. (required) *callback*: _FUNCTION_ - The callback to fire when the update is complete

### Example
```
self.model.update(id, { completed: completed }, function () {
    self.view.render('elementComplete', {
        id: id,
        completed: completed
    });
});
```

## Removing todo item
Removes a model from storage

### Arguments
Takes 2 arguments:
1. (required) *id*: _NUMBER_ - The ID of the model to remove
2. (required) *callback*: _FUNCTION_ - The callback to fire when the removal is complete.

### Example
```
this.model.remove(id, function () {
    this.view.render('removeItem', id);
});
```

## Removing all todo items
Will remove ALL data from storage.

### Arguments
Takes 1 arguments:
1. (required) *callback*: _FUNCTION_ - The callback to fire when the storage is wiped.

### Example
```
this.model.drop(function () {
    console.log('items have been removed');
});
```

## Getting statistics
Returns a count of all todos

### Arguments
Takes 1 argument:
1. (required) *callback*: _FUNCTION_ - The callback to fire when the statics are returned

### Example
```
this.model.getCount(function () {
    console.log('stats have been given');
});
```


