Controller component acts a controller between View and Model components.

## Creating Controller
Takes a model and view and acts as the controller between them

### Arguments
Takes 2 arguments:
1. (required) *model*: _OBJECT_ - The model instance
2. (required) *view*: _OBJECT_ - The view instance

### Example
`
this.controller = new app.Controller(this.model, this.view);
`

## Load and initialize the view
Loads and initialises the view

### Arguments
Takes 1 arguments:
1. (required) *locationHash*: _STRING_ - '' or 'active' or 'completed'

### Example
`
todo.controller.setView(document.location.hash);
`

## Display all todo items
An event to fire on load. Will get all items and display them in the todo-list

### Example
`
todo.controller.showAll();
`

## Display active todo items
Renders all active tasks

### Example
`
todo.controller.showActive();
`

## Display completed todo items
Renders all completed tasks

### Example
`
todo.controller.showCompleted();
`

## Add todo item
An event to fire whenever you want to add an item. Simply pass in the event
object and it'll handle the DOM insertion and saving of the new item.

### Arguments
Takes 1 arguments:
1. (required) *title*: _STRING

### Example
`
self.addItem(title);
`

## Edit todo item
Triggers the item editing mode.

### Arguments
Takes 1 argument:
1. (required) *id*: _NUMBER_ - The id of the todo item

### Example
`
self.editItem(item.id);
`

## editItemSave
Finishes the item editing mode successfully.

### Arguments
Takes 2 arguments:
1. (required) *id*: _NUMBER_ - The id of the todo item
2. (required) *title*: _STRING_ - New title

### Example
`
self.editItemSave(item.id, 'New title');
`

## editItemCancel
Finishes the item editing mode successfully.

### Arguments
Takes 1 argument:
1. (required) *id*: _NUMBER_ - The id of the todo item

### Example
`
self.editItemCancel(item.id);
`

## removeItem
By giving it an ID it'll find the DOM element matching that ID,
remove it from the DOM and also remove it from storage.

### Arguments
Takes 1 argument:
1. (required) *id*: _NUMBER_ - The ID of the item to remove from the DOM and

### Example
`
self.removeItem(item.id);
`

## removeCompletedItems
Will remove all completed items from the DOM and storage.

### Example
`
self.removeCompletedItems();
`

## toggleComplete
Give it an ID of a model and a checkbox and it will update the item
in storage based on the checkbox's state.

### Arguments
Takes 1 argument:
1. (required) *id*: _NUMBER_ - The ID of the element to complete or uncomplete
2. (required) *completed*: BOOLEAN - The checkbox to check the state of complete or not
3. (optional) *silent*: _BOOLEAN_ - silent Prevent re-filtering the todo items

### Example
`
self.removeItem(item.id, item.completed);
`

## toggleAll
Will toggle ALL checkboxes' on/off state and completeness of models. Just pass in the event object.

### Arguments
Takes 1 argument:
1. (required) *completed*: _BOOLEAN

### Example
`
self.toggleAll(status.completed);
`

## _updateCount
Updates the pieces of the page which change depending on the remaining
number of todos.

### Example
`
self.updateCount();
`

## _filter
Re-filters the todo items, based on the active route.

### Arguments
Takes 1 argument:
1. (required) *force*: _BOOLEAN_ - forces a re-painting of todo items.

### Example
`
self._filter(true);
`

## _updateFilterState
Simply updates the filter nav's selected states

### Arguments
Takes 1 argument:
1. (required) *currentPage*: _NUMBER_ - current page number

### Example
`
self._updateFilterState(1);
`





