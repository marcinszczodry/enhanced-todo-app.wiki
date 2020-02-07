Template component is used to generate HTML structure for todo item. This component's methods don't manipulate the DOM directly.

## Creating template
Sets up defaults for all the Template methods such as a default template

### Example
`
window.app.Template = Template;
`

## Create `<li>` element for todo item
Creates an `<li>` HTML string and returns it for placement in your app.
NOTE: In real life you should be using a templating engine such as Mustache
or Handlebars, however, this is a vanilla JS example.

### Arguments
Takes 1 argument:
1. (required) *data*: _OBJECT_ - The object containing keys you want to find in the template to replace.

### Returns
1. HTML String of an `<li>` element __STRING__

### Example
```
view.show({
    id: 1,
    title: "Hello World",
    completed: 0,
});
```

## Remaining todos' counter
Displays a counter of how many to dos are left to complete

### Arguments
Takes 1 argument:
1. (required) *activeTodos*: _NUMBER_ - The number of active todos

### Returns
1. String containing the count __STRING__

### Example
```
const counterHTML = view.itemCounter();
```

## "Clear completed" button's text
Updates the text within the "Clear completed" button

### Arguments
Takes 1 argument:
1. (required) *completedTodos*: _NUMBER_ - The number of completed todos

### Returns
1. String containing the count __STRING__

### Example
```
const btnClearCompletedText = view.clearCompletedButton();
```
