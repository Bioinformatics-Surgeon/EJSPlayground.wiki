## Things to remeber

- Beware that etracitn ga method does nto binf the method's receiver to its object.
- When passing an object's method to a higer-order fucniton, use an anaonymounds function to call the method on the appropriate receiver.
- Use _bind_ as a shorthand for creating a function bound to the appropriate receiver.

### Notes

- a functions receiver is determined by how it is called
  - the implementaion for _forEach_ used the gloabl object as teh default reciever
    - the _forEach_ method allows callers to provide an optinals argument to use as the receiver of its callback
