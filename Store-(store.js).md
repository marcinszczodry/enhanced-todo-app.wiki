Store component is used to manipulate todo items in the browser's local memory (cache).

## Creating todos collection
Creates a new client side storage object and will create an empty collection if no collection already exists.

### Arguments
Takes 2 arguments:
1. (required) *name*: _STRING_ - name of our DB we want to use
2. (required) *callback*: _FUNCTION_ - our fake DB uses callbacks because in real life you probably would be making AJAX calls

### Example: Create new todos collection with the name 'personal list' and store it inside 'storage' constant.
`
const storage = new app.Store('personal list');
`

## Get todos from collection based on a query
Finds items based on a query given as a JS object.

### Arguments
Takes 2 arguments:
1. (required) *query*: _OBJECT_ - The query to match against (i.e. {foo: 'bar'})
2. (required) *callback*: _FUNCTION_ - callback	 The callback to fire when the query has completed running

### Example
```
db.find({foo: 'bar', hello: 'world'}, function (data) {
    // data will return any items that have foo: bar and
    // hello: world in their properties
});
```

## Get all todos from collection
Will retrieve all data from the collection

### Arguments
Takes 1 argument:
1. (required) *callback*: _FUNCTION_ - callback	 The callback to fire upon retrieving data

### Example
```
db.findAll( () => {
    console.log('callback ran after retrieved todos array');
});
```

## Saving todo to collection
Will save the given data to the DB. If no item exists it will create a new item, otherwise it'll simply update an existing item's properties

### Arguments
Takes 3 arguments:
1. (required) *callback*: _OBJECT_ - updateData	 The data to save back into the DB
2. (required) *callback*: _FUNCTION_ - callback	 The callback to fire after saving
3. (optional) *callback*: _NUMBER_ - id	 An optional param to enter an ID of an item to update

### Example
`
this.storage.save(newItem, callback);
`

## Removing todo from collection
Will remove an item from the Store based on its ID

### Arguments
Takes 2 arguments:
1. (required) *callback*: _NUMBER_ - id	 The ID of the item you want to remove
2. (required) *callback*: _FUNCTION_ - callback	 The callback to fire after removing

### Example
`
this.storage.remove(id, callback);
`

## Removing all todos
Will drop all storage and start fresh

### Arguments
Takes 1 argument:
1. (required) *callback*: _FUNCTION_ - callback	 The callback to fire after dropping the data

### Example
```
this.storage.drop( () => {
    console.log('callback ran after collection dropped');
});
```
