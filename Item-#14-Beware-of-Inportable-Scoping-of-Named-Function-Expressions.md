## Things to remember

- Use named function expression to improve stack traces in _Error_ object and debuggers
- Beware of pollution of function expression scope with _Object.prototype_ in ES3 and buggy JavaScript environments.
- Beware of hoisting and duplicate allocation of named function expression in buggy JavaScript environments.
- Consider avoiding named function expression or removing them before shipping.
- If you are shipping in properly implemented ES5 environments, you've got nothing to worry about.

#### Notes

- JS functions change meaning depending on the context.
- naming funciton expressions aids in debugging becasue more modern browsers produce stack traces for _Error_ objects and the name of the functiong expression is typically used for its entry in a stack trace.
- Avoid using names for varaibles that are held within the _Object.prototype_
