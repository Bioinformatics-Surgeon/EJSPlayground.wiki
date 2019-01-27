## Things to remember

- Functions can refer to vaiables defined in outer scopes.
- Closures can outlive the fucntion that creates them.
- Closures internally store references to their outer variables, and can both read and update their stored variables.

### Understanding closures only requires learning three essentail facts.

1. First is that JavaScripts allows you to refer to variables that were defined outside of the current function.
2. Functions can refer to vaiables defined in outer functions even after those outer functions have returned!
   - JavaScript functions are first-class objects.
     - that means that you can return an inner function to be called sometime later on.
3. Closures can update the values of outer variables
   - Closures store a reference to the outer variables instead of their values

#### More on #2

- JS function values contain more information than just the code required to execute when they are called. They also internally store any variables they may refer to that are defined in thier enclosing scopes.
- Functions that track variables from within thier scope are know as closures.
- JS provides a special syntax for construction closures, the function expression.
