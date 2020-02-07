Helpers are methods available in the Window object that are shorthand versions of native methods to perform certain tasks easier, such as selecting DOM elements or adding event listeners. Their source can be accessed under js/helpers.js.

## Selecting DOM elements (qs, qsa)
There are two ways of selecting DOM elements. If you want to retrieve single element, use method `Window.qs`. If you wish to retrieve multiple elements, use `Window.qsa`. Those are shorthands to native `Object.querySelector` and `Object.querySelectorAll` respectively.

### Arguments
Both of these methods, take two arguments:
1. (required) *selector*: _STRING_
2. (optional) *scope*: _OBJECT_

### Example 1: Get anchor from the first div
`
qs('a'), 'div'
`

### Example 2: Get all anchors from the element with id 'my-id'
`
qsa('a'), '#my-id'
`

## Adding event listeners ($on)
Use `Window.$on` as a shorthand to `Object.addEventListener`, to add an event listener to any element on page.

### Arguments
The method takes four arguments:
1. (required) *target*: _OBJECT_
2. (required) *type*: _STRING_
3. (required) *callback*: _FUNCTION_
4. (optional) *useCapture*: _BOOLEAN_

### Example: Listen for click on the element with id 'click' and log some text
`
$on('#click', 'click', () => console.log('Hit'))
`

## Find the element's parent with the given tag name ($parent)
Use `Window.$parent` to return an Object that is the parent (DOM element) of the given tag name.

### Arguments
Takes 2 arguments:
1. (required) *element*: _OBJECT_
2. (required) *selector*: _STRING_

### Example: Get the parent of li element
`
const li = $parent(element, 'li');
`