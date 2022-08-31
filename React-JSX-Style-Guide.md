_Our approach to React and JSX_

## Table of Contents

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
11. [Reference](#reference)

## Basic Rules
- only include one React component per file.
- always use JSX syntax.

**[⬆ back to top](#table-of-contents)**

## Naming
- **Extensions:** Use `.jsx` extension for React components.

- **Filename:** Use PascalCase for filenames. E.g., `ReservationCard.jsx`.

- **Reference Naming:** Use PascalCase for React components and camelCase for their instances.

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

- **Component Naming:** Use the filename as the component name. For example, `ReservationCard.jsx` should have a reference name of `ReservationCard`.

- **Props Naming:** Avoid using DOM component prop names for different purposes.
```jsx
// bad
<MyComponent style="fancy" />

// bad
<MyComponent className="fancy" />

// good
<MyComponent variant="fancy" />
```

**[⬆ back to top](#table-of-contents)**

## Props
- always use camelCase for prop names, or PascalCase if the prop value is a React component.

**[⬆ back to top](#table-of-contents)**

## Quotes
- Always use double quotes (") for JSX attributes, but single quotes (') for all other JS.

**[⬆ back to top](#table-of-contents)**

## Spacing
- always include a single space in a self-closing tag.
- do not pad JSX curly braces with spaces. 
- E.g. `<Foo bar={baz} />`

**[⬆ back to top](#table-of-contents)**

## Components
- use functional components over class components.
```jsx
// bad
class Hello extends React.Component {

    constructor(props) {
    super(props);
    this.state = {
      name: props.name
    };
  }

  render() {
    return <h1>Hello, {this.state.name}</h1>;
  }
}

// good
function Welcome(props) {
    const [timeOfDay, setTimeOfDay] = useState('morning');

    return <h1>Hello, {props.name}, good {timeOfDay}</h1>;
}
```

**[⬆ back to top](#table-of-contents)**

## Tags
- always self-close tag with no children.

**[⬆ back to top](#table-of-contents)**

## Formatting
- run prettier with eslint rule.
- [eslint-plugin-prettier](https://github.com/prettier/eslint-plugin-prettier)

**[⬆ back to top](#table-of-contents)**

## Methods
- use arrow functions to close over local variables.
```jsx
function ItemList(props) {
  return (
    <ul>
      {props.items.map((item, index) => (
        <Item
          key={item.key}
          onClick={(event) => { doSomethingWith(event, item.name, index); }}
        />
      ))}
    </ul>
  );
}
```

**[⬆ back to top](#table-of-contents)**

## Reference
- [Airbnb React/JSX style guide](https://github.com/airbnb/javascript/tree/master/react)

**[⬆ back to top](#table-of-contents)**