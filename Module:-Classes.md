# Module: Classes

First, import the `classes` module.

```javascript
import { classes } from 'cookcup'
```

Now, the `add`, `has`, `remove` and `toggle` methods implements the `classList` property and are available to handle HTML classes.

## `add`

Set one or many classes to elements.

```javascript
classes('div').add('first', 'second')
```

## `has`

Test if has all classes in all elements.

```javascript
classes('div').has('first', 'second')
```

## `remove`

Remove one or many classes from elements.

```javascript
classes('div').remove('first', 'second')
```

## `toggle`

Toggle a single class for all elements.

```javascript
classes('div').toggle('single')
```

The second parameter is `force`, which expect a `Boolean` value. The class will be added always when `force` is `true` and remove if `false`. 

```javascript
classes('div').toggle('single', Math.random() < 0.5)
```

In the above example the `force` parameter is a condition that returns `true` or `false` randomically.