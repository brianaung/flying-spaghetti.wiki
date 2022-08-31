# JavaScript Style Guide
_Our approach to Javascript

## Table of Content

[Variables](#variables)
[Reference](#reference)

## Variables
- always use `const` or `let` to declare a variable.
- avoid polluting the global namespace.

## Functions
- Use named function expressions instead of function declarations.
```javascript
// bad
function foo() {
  // ...
}

// bad
const foo = function () {
  // ...
};

// good
// lexical name distinguished from the variable-referenced invocation(s)
const short = function longUniqueMoreDescriptiveLexicalFoo() {
  // ...
};
```
- however, when you must use an anonymous function (as when passing an inline callback), use arrow function notation.
```javascript
// bad
[1, 2, 3].map(function (x) {
  const y = x + 1;
  return x * y;
});

// good
[1, 2, 3].map((x) => {
  const y = x + 1;
  return x * y;
});
```

## Reference
- [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html#formatting-column-limit)
- [Airbnb Javascript Style Guide](https://github.com/airbnb/javascript)