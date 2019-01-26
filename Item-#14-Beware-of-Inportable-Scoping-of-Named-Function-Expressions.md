## Things to remember

- Use named function expression to improve stack traces in _Error_ object and debuggers
- Beware of pollution of function expression scope with _Object.prototype_ in ES3 and buggy JavaScript environments.
- Beware of hoisting and duplicate allocation of named function expression in buggy JavaScript environments.
- Consider avoiding named function expression or remving them before shipping.
- If you are shipping in properly implemented ES5 encironments, you've got nothing to worry about.
