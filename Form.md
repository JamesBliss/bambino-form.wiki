# Form

The `<Form />` component is the most important element of the puzzle, it controls the flow and logic of all that reside within it.

`<Form />` is the place you set a parent schema, initial data set and the submit function.

## Props

| Name           | type           | require | default | description                                                              |
|----------------|----------------|---------|---------|--------------------------------------------------------------------------|
| initialValues  | object         | false   | {}      | Initial values to populate the form                                      |
| schema         | any            | false   | null    | Overall yup validation object. ❗️ Will override inline field level schema |
| children       | any            | true    |         | Any react childrent you would like 😁                                     |
| onSubmit       | func           | true    |         | Function which returns the data object and a resetForm function          |
| fieldDebounced | number         | false   | 10      | Debounces the handleFieldValidation function                             |
| tagName        | string || func | false   | 'form'  | Element / tag the wrapper of the children that are rendered  

## Basic usage

[![View: Form - Basic usage](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/form-basic-usage-luqsk?fontsize=14)

## Initial values

[![View: Form - Initial values](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/form-initial-values-p9zhw?fontsize=14)

## Schema

[![View: Form - Schema](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/form-schema-z76cz?fontsize=14)