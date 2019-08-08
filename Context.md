The `<Context />` offers access to various props without going through other hooks and components. If you want direct access to the context powering the current form this is you go to!

## Bag

| Name                  | Type             | Description                                                                  |
|-----------------------|------------------|------------------------------------------------------------------------------|
| initialValues         | object           | Initial values that have populated the form                                  |
| errors                | object           | Object of errors, this will have keys generated from field names and scopes. |
| scopePath             | string || number | Used in the `<Scope />` component to nest values / errors                    |
| registerField         | func             | Function to add field into the `<Form />` state                              |
| unregisterField       | func             | Function to remove field from `<Form />` state                               |
| getFields             | func             | Returns current values and schema from registered fields within `<Form />`   |
| handleFieldValidation | func             | Function which validates a single field. Expects a name and value.           |
| handleResetForm       | func             | Function which will clear all registered fields data                         |
| handleSubmit          | func             | Function which will run the submit function within `<Form />`                |

## Basic usage
[![View Context - What is inside](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/context-what-is-inside-429m8?fontsize=14)

## Disable Submit

With this contextual power you can do things like disabling the submit if there are errors.

[![View Context - Disable submit](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/context-disable-submit-419zm?fontsize=14)

I'll leave you to come up with more 😅