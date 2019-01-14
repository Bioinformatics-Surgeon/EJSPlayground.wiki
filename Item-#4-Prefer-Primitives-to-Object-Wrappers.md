## Things to remember

- Object wrappers for primitive types do not have the same behavior as their primitive values when compared for equality.
- Getting and setting priorities on primitives implicitly creates objects wrappers.

### Notes

- JavaScript has five types of primitive values:

1. booleans
2. numbers
3. strings
4. null
5. undefined

- Confusingly _typeof_ null is " object ", even though ECMA-Script decribes it as a distinct type.

- a sting made using a constructor will make a true object that behaves similiar to a string but one can't compare contents of two distinst String objects using built in operators
