## Things to remember 

* Type errors can be silently hidden by implicit coercions.
* The + operator is overloaded to do addition or string concatenation depending on its arguments types.
* Objects are coerced to numbers via _valueOf_ and to string via _toString_.
* Objects with _valueOf_ methods should implement a _toString_ method that provides a string representation of the number produced by _valueOf_.
* Use _typeof_ or comparison to _undefined_ rather than truthiness to test for undefined values. 