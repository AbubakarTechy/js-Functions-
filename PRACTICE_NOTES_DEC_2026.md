# JavaScript Functions and Scope

## Function forms
```js
function add(a, b) {
  return a + b;
}

const multiply = (a, b) => a * b;

function greet(name = "Guest") {
  return `Hello, ${name}!`;
}
```

## Key ideas
- Parameters are names listed in a function definition; arguments are values passed when calling it.
- `return` sends a result back to the caller.
- Local variables belong to their function or block scope.
- Arrow functions use lexical `this` and are useful for callbacks.

Practice: write a function that accepts an array of numbers and returns the largest value.