# Guide: Writing a module

A module can add methods into the **CookCup** root. There is a native method called `extends` which must be invoked to merge your custom methods with the library.

In the example below we'll implement two custom methods which will paint the `color` and the `background-color` with a custom color respectively.

```javascript
CookCup.extends({
  color (color) {
    for (let element of this) {
      element.style.color = color
    }

    return this
  },

  fill (color) {
    for (let element of this) {
      element.style.backgroundColor = color
    }

    return this
  }
})
```

As you can see, we have returned `this` in the methods to enable chaining, so you can use it like this to paint all `div`'s:

```javascript
// First of all, store the elements.
const elements = new c('div')

// Now you can chain the methods.
elements.color('red').fill('yellow')
```

There is a _one more thing_ stuff: you can also input a `function` to `extends` which must return an `object` with the methods:

```javascript
CookCup.extends(function () {
  function borderColor (color) {
    for (let element of this) {
      element.style.borderColor = color
    }

    return this
  }

  return {
    borderColor
  }
})
```

Note that we always loop the elements (`for (let element of this) {}`) to apply the changes for all.