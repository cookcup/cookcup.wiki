# Module: Attributes

Each example show an `elements` variable which can be defined by:

```javascript
const elements = new c('a')
```

## `getAttribute(attribute)`

Return the attribute value for the first element only.

```javascript
elements.getAttribute('href')
```

## `hasAttribute(attributes)`

Test if has all attributes in the elements.

```javascript
elements.hasAttribute('href', 'target')
```

The test only will return `true` if all elements has all attributes.

## `removeAttribute(attributes)`

Remove one or many attributes from elements.

```javascript
elements.removeAttribute('href', 'target')
```

## `setAttribute(attributes, value)`

Set one or many attributes for elements.

```javascript
elements.setAttribute('target', '_blank')
```

For many attributes, use an object.

```javascript
elements.setAttribute({
  href: 'https://www.example.com',
  target: '_blank'
})
```