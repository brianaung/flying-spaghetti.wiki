_Our approach to Javascript_

## Table of Contents

1. [Naming](#naming)
2. [Variables](#variables)
3. [Functions](#functions)
4. [Modules](#modules)
5. [Formatting](#formatting)
6. [Reference](#reference)

## Naming
- avoid single letter names.
- use camelCase when naming objects, functions, and instances.
- use PascalCase only when naming classes.
- a base filename should exactly match the name of its default export.
```javascript
export default const foo = () => {
    ...
}

import foo from './bar/foo.js'

// for classes use PascalCase
export default Foo() {
    ...
}

import Foo from './bar/Foo.js'
```

**[⬆ back to top](#table-of-contents)**

## Variables
- always use `const` or `let` to declare a variable.
- avoid polluting the global namespace.

**[⬆ back to top](#table-of-contents)**

## Functions
- Use arrow function expressions instead of function declarations.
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
const foo = () => {
  // ...
};
```

- also, when you must use an anonymous function (as when passing an inline callback), use arrow function notation.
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

## Modules
- use ES6 instead CommonJS modules.
```javascript
// bad
modules.export = foo;
const foo = require('./foo');

// good
export default { foo }
import foo from './foo.js';
```

**[⬆ back to top](#table-of-contents)**

## Formatting
- use [Prettier](https://github.com/prettier/eslint-plugin-prettier) following eslint guideline to format code.

#### to detect errors
```
npm run lint
```
#### to fix fixable errors
```
npm run lint:fix
```
#### to format code
```
npm run prettier
```

**[⬆ back to top](#table-of-contents)**

## Reference
- [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html#formatting-column-limit)
- [Airbnb Javascript Style Guide](https://github.com/airbnb/javascript)

**[⬆ back to top](#table-of-contents)**