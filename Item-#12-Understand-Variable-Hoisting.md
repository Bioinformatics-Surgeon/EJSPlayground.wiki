## Things to remember

- Variable declarations within a block are implicitly hoisted to the top of their enclosing function.
- Redeclarations of a variable are treated as a single variable.
- Consider manually hoisting local varable delcalrations to avoid confusion.

#### Notes

- JS variables are function-scoped rather than block-scoped
- Think of JS hositing behavior in a two part declaration: a decalration and then an assigment.
  - the variable is in the scope of the function but it is only assigned when the var/let/const keyword is used.
- The one exception to JS block-scoping is the try ... catch
  - try ... catch binds a caught exceotion to a variable that is scoped just to the catch block.
