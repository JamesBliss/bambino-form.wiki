The `<Scope />` component is a magical component which allows you to nest fields!

## Props

| Name     | Type             | Required | Default | Description                                                                           |
|----------|------------------|----------|---------|---------------------------------------------------------------------------------------|
| path     | string || number | true     |         | New path of child elements to sit in. Number = ID in an arrya. String = key in object |
| children | any              | true     |         | Children to render                                                                    |

## Basic usage
[![View Scope - basic usage](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/scope-basic-usage-kj2j7?fontsize=14)

## Usage with arrays!
[![View Scope - usage with arrays](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/scope-usage-with-arrays-9szqw?fontsize=14)