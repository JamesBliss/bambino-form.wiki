Setup is as simple as including bambino-form as a dependancy:

```js
npm install bambino-form

yarn add bambino-form
```
and then importing into a [react](https://reactjs.org/) component. Either class or function.

```js
import React from 'react';
// You can import directly or import from the overall package.
// import Form from 'bambino-form/Form' || import { Form } from 'bambino-form'
// but I prefer to do it like this!
import Form from 'bambino-form/Form';

const FancyForm = () => {
  return (
    <Form>
      {/* You are ready to add input / selects / checkboxes / date pickers / etc to your form! */}
    </Form>
  )
}
```

Once you have the above you are good to go!

[![Initial starting point](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/form-basic-usage-n24ty?fontsize=14)
