# FlyingSpaghetti Style Guides

## React/JSX Style Guide

_Our approach to React and JSX_

### Table of Content

1. [Basic Rules](#basic-rules)
2. [Naming](#naming)
3. [Components](#components)
4. [Alignment](#alignment)
5. [Quotes](#quotes)
6. [Spacing](#spacing)
7. [Props](#props)
8. [Parenthesis](#parenthesis)
9. [Tags](#tags)
10. [Methods](#methods)

### Basic Rules
* only include one React component per file.
* always use JSX syntax. 

### Naming
* **Extensions:** Use `.jsx` extension for React components. eslint: [react/jsx-filename-extension](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-filename-extension.md)

* **Filename:** Use PascalCase for filenames. E.g., `ReservationCard.jsx`.

* **Reference Naming:** Use PascalCase for React components and camelCase for their instances.

```jsx
// bad
import reservationCard from './ReservationCard';

// good
import ReservationCard from './ReservationCard';

// bad
const ReservationItem = <ReservationCard />;

// good
const reservationItem = <ReservationCard />;
```

* **Component Naming:** Use the filename as the component name. For example, `ReservationCard.jsx` should have a reference name of `ReservationCard`. However, for root components of a directory, use `index.jsx` as the filename and use the directory name as the component name:

```jsx
// bad
import Footer from './Footer/Footer';

// bad
import Footer from './Footer/index';

// good
import Footer from './Footer';
```

* **Props Naming:** Avoid using DOM component prop names for different purposes.
```jsx
// bad
<MyComponent style="fancy" />

// bad
<MyComponent className="fancy" />

// good
<MyComponent variant="fancy" />
```

### Components

### Alignment

### Quotes

### Spacing

### Props

### Parenthesis

### Tags

### Methods
