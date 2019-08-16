`useDefault` is a helpful hook which implements the form field logic. This gives you access to many props and some props that behave in a way I prefer. See `onChange` and `onBlur` but you can opt in or out for these.

## Base behaviour

- `onChange` the field will run field level validation
- `onBlur` the field will run field level validation
- Returns props to be spread onto react/html elements including aria label.

## Props
| Name       | Type                                                    | Required | Default | Description                                                                  |
|------------|---------------------------------------------------------|----------|---------|------------------------------------------------------------------------------|
| name       | string or number                                        | true     |         | name to map into data structure of `<Form />`                                |
| ref        | function and/or object with current instance of element | true     |         | ref which is required to be put on form element                              |
| schema     | yup validation object                                   | false    | null    | validation for the field                                                     |
| value      | any                                                     | false    | null    | useful to set field level default value if no `<Form />` level initialValues |
| parseValue | function                                                | false    | null    | custom parse function for the value                                          |
| path       | string or number                                        | false    | 'value' | where the value can be found in the ref                                      |

## Bag

| Name         | Type                                                    | Description                                                   |
|--------------|---------------------------------------------------------|---------------------------------------------------------------|
| ref          | function and/or object with current instance of element | ref which is required to be put on form element               |
| fieldName    | string                                                  | Name of the field                                             |
| id           | string                                                  | Mapped to fieldName                                           |
| name         | string                                                  | Mapped to fieldName                                           |
| 'aria-label' | string                                                  | Mapped to fieldName                                           |
| defaultValue | any                                                     | Ether defaultValue passed into form or value passed into hook |
| error        | string                                                  | Error if one exists for the field                             |
| onChange     | function                                                | Expects object with target e.g. `{ target: ref }` or event                                         |
| onBlur       | function                                                | Expects object with target e.g. `{ target: ref }` or event  

### Simple implementation

```js
import React from "react";

import useDefault from "bambino-form/useDefault";

export default function Input({ name }) {
  const ref = React.useRef(null);
  const { fieldName, defaultValue, error } = useDefault({
    name,
    ref
  });

  return (
    <>
      <input
        ref={ref}
        id={fieldName}
        name={fieldName}
        defaultValue={defaultValue}
      />
      {error && <span>{error}</span>}
    </>
  );
}
```

### Simple implementation with setting initial value implementation

```js
import React from "react";

import useDefault from "bambino-form/useDefault";

export default function Input({ name }) {
  const ref = React.useRef(null);
  const { fieldName, defaultValue, error } = useDefault({
    name,
    ref,
    value: "what ever the hell you want!"
  });

  return (
    <>
      <input
        ref={ref}
        id={fieldName}
        name={fieldName}
        defaultValue={defaultValue}
      />
      {error && <span>{error}</span>}
    </>
  );
}
```

## [Try it out on codesandbox](https://codesandbox.io/s/bambino-template-2uzb9?fontsize=14)
