# Module: Attributes

First, import the `attributes` module.

```javascript
import { attributes } from 'cookcup'
```

Now, the `get`, `has`, `remove` and `set` methods are available to handle HTML attributes.

## `get`

Return the attribute value for the **first** element only.

```javascript
attributes('a').get('href')
```

## `has`

Test if has all attributes in the all elements and return `true` or `false`.

```javascript
attributes('a').has('href', 'target')
```

Note it will return `true` only if all elements has all attributes.

## `remove`

Remove one or many attributes from elements.

```javascript
attributes('a').remove('href', 'target')
```

## `set`

Set or update attributes for elements.

```javascript
attributes('a').set('target', '_blank')
```

For many attributes, use an object.

```javascript
attributes('a').set({
  href: 'https://www.example.com',
  target: '_blank'
})
```