## Overloading a built-in Class

- @2021-09-24
- [Classes are not just syntactic sugar for the prototypal pattern](https://stackoverflow.com/questions/36419713/are-es6-classes-just-syntactic-sugar-for-the-prototypal-pattern-in-javascript/47671709)
- [JavaScript has no user-defined operator overloading](https://stackoverflow.com/questions/43369984/change-behavior-of-operators)
- But the value get by `valueOf()` can be overloaded [like this](https://stackoverflow.com/questions/19620667/javascript-operator-overloading)

## Class inheritance

- @2021-10-04
- `class B extends A` needs to call `super()` and the return value(constructed class instance) of `A.constructor()` is stored in `B.this`.

## `Object.assign()`

- @2021-10-21
- will change first var.
