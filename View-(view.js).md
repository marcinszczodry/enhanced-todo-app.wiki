View component manipulates the DOM, based on templates provided through methods of the Template component (template.js). 

## Creating View
View that abstracts away the browser's DOM completely.
It has two simple entry points:
 - bind(eventName, handler)
 - Takes a todo application event and registers the handler
 - render(command, parameterObject)
 - Renders the given command with the options

### Arguments
Takes 1 argument:
1. (required) *template*: _OBJECT_ - a Template instance (template.js)

### Example
`
this.template = new app.Template();
`