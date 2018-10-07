# Module: Classes

These methods implements the `classList` property.

1. [`addClass(classes)`](#addclassclasses)
2. [`hasClass(classes)`](#hasclassclasses)
3. [`removeClass(classes)`](#removeclassclasses)
4. [`toggleClass(className, force)`](#toggleclassclassname-force)

Each example show an `elements` variable which can be defined by:

```javascript
const elements = new c('div')
```

## `addClass(classes)`

Set one or more classes to elements.

```javascript
elements.addClass('first', 'second')
```

## `hasClass(classes)`

Test if has all classes inside elements.

```javascript
elements.hasClass('first', 'second')
```

The test only will return `true` if all elements has all classes.

## `removeClass(classes)`

Remove one or more classes from elements.

```javascript
elements.removeClass('first', 'second')
```

## `toggleClass(className, force)`

Toggle a single class for all elements.

```javascript
elements.toggleClass('single')
```

The second parameter is `force`, which expect a `Boolean` value. The class will be added always when `force` is `true` and remove if `false`. 

```javascript
elements.toggleClass('single', Math.random() < 0.5)
```

In the above example the `force` parameter is a condition that returns `true` or `false` randomically.