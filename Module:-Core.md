# Module: Core

These are the built-in public methods.

1. [`.find(selector)`](#findselector)
2. [`.first()`](#first)
3. [`.index(index)`](#indexindex)
4. [`.last()`](#last)

Each example show an `elements` variable which can be defined by:

```javascript
const elements = new c('div')
```

## `.find(selector)`

Find elements inside the current context by a new selector.

```javascript
const links = elements.find('li a')
```

## `.first()`

Return the first element.

```javascript
elements.first()
```

## `.index(index)`

Return element by the index.

```javascript
elements.index(2)
```

This example will return the third element, because the index starts at 0.

## `.last()`

Return the last element.

```javascript
elements.last()
```