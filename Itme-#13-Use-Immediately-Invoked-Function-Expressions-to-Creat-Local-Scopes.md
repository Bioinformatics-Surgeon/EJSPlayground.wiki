## Things to remember

- Understand the difference between **binding** and **assignment**.
- Closures capture their outer vaiables by reference, not by value.
- Use immediately invoked function expressions (IIFEs) ("iffys") to create local scopes.
- Be aware of the cases where wrapping a block in an IIFE can change its behavior. (cannot contain break or continue, **this** may have an altered meaning)

#### Notes

- Closures store their outer vaiables by reference, not by value.
- A good work around for JS not having block scope is to use 'iffys' or IIFE
- Be careful with "iffys" to creat a local scope becasue wrapping a block in a function can introduce some subtile cahnges to the block
  - the block cannot contain any break or continue statements that jump outside of a function
  - if the block refers to _this_ or special _arguments_ variable the IIFE changes the meaning
