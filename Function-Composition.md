# Goal
I want to be able to easily compose two functions without thinking much about it.

The target syntax is,
```js
const square = (val) => val * val;
const sum = (a, b) => a + b;

const sumAndSquare = square * sum;
console.log(sumAndSquare(2, 3)); // Returns 25
```

# Notes

The default javascript behavior when you multiply a function with anything is NaN. I can take advantage of this. I can turn this,
```js
const sumAndSquare = square * sum;
```
into
```js
const sumAndSquare = (...params) => square(sum(...params));
```

How about function definitions? I think the same logic applies. When you multiply two function you'll end up getting an arrow function that is the composition of them. This will preserve scope.

Why does this look so easy to implement?