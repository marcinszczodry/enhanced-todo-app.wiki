Store component is used to manipulate todo items in the browser's local memory (cache).

## Creating todos collection
Creates a new client side storage object and will create an empty collection if no collection already exists.

### Arguments
Takes 2 arguments:
1. (required) *name*: _STRING_ - name of our DB we want to use
2. (required) *callback*: _FUNCTION_ - _our fake DB uses callbacks because in real life you probably would be making AJAX calls

### Example: Get the parent of li element
`
const storage = new app.Store('personal list');
`