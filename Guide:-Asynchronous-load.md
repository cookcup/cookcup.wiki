# Guide: Asynchronous load

It is strongly recommended that you load the script with the `async` attribute.

```html
<script async src="...">
```

You can handle with it using the **AMD (Asynchronous Module Definition)** or a **custom implementation**.

## AMD (Asynchronous Module Definition)

AMD is a module format built for the browser. For more information, we recommend [require.js documentation](https://requirejs.org/docs/whyamd.html).

```javascript
define(['cookcup'], function (c) {
  // Your code goes here.
})
```

## Custom Implementation

Give a identifier for the JavaScript tag.

```html
<script async src="..." id="cookcup">
```

Now bind the loaded event on your JavaScript.

```javascript
function ready() {
  CookCup.ready(function() {
    // Your code goes here.
  })
}

// Is it loaded?
const script = document.getElementById('cookcup')

if (script.readyState !== 'loading') {
  ready()
} else {
  document.addEventListener('load', ready)
}
```