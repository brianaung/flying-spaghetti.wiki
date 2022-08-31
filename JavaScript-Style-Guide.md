_Our approach to Javascript_

## Table of Contents

1. [Naming](#naming)
2. [Variables](#variables)
3. [Formatting](#formatting)
3. [Reference](#reference)

## Naming
- avoid single letter names.
- use camelCase when naming objects, functions, and instances.
- use PascalCase only when naming classes.
- a base filename should exactly match the name of its default export.

**[⬆ back to top](#table-of-contents)**

## Variables
- always use `const` or `let` to declare a variable.
- avoid polluting the global namespace.

**[⬆ back to top](#table-of-contents)**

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

**[⬆ back to top](#table-of-contents)**

## Formatting
- use [Prettier](https://github.com/prettier/eslint-plugin-prettier) following es

**[⬆ back to top](#table-of-contents)**

## Reference
- [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html#formatting-column-limit)
- [Airbnb Javascript Style Guide](https://github.com/airbnb/javascript)

**[⬆ back to top](#table-of-contents)**