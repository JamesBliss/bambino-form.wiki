# Check

This exported component is not expected to be your solution within a project but more an example of how to use the library.

## Props

TODO: add prop table

## Basic usage
[![View Check - Basic usage](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/check-basic-usage-dvjtp?fontsize=14)

## Inline schema usage
<Playground>
  <Form onSubmit={ _ => _}>
    <Check
      name='have_hands'
      label='Do you have hands?'
      schema={ bool().oneOf([true], 'Field must be checked') }
    />
  </Form>
</Playground>