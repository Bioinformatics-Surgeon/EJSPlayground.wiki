## Things to remember

- JavaScript strings consist of 16-bit code units, not Unicode code points.
- Unicode code points 2<sup>16</sup> and above are represented in JavaScript by two code units, know as a surrogate pair.
- Surrogate pairs throw off string elements counts, affecting **length**, **charAt**, **charCodeAr**, and regular expression patterns such as ( "." ).
- Use third-party libraries for writing code point-aware string manipulation.
- Whenever you are using a library that works with strings, consult the documentation to see how it handles the full range of code points.

### Notes

> Every unit of text of all the world's writing systems is assigned a unique integer between 0 and 1,114,111, known as code point in Unicode terminoogy.

- Unicode allows multiple different binary encodings of code points.
  - Different encodings make trade-offs between the amount of storage required for a string and the speed of operations such as indexing inot a string.
- There are mulitple standards:
  - UTF-8, UTF-16, and UTF-32 are the most popular.
- Current Unicode Standard has a current range of 2<sup>20</sup>
  - There are 17 subranges with 2<sup>16</sup> codes points each.
  - The first is know as the Basic Multilingual Plane ( BMP ) and consist of the original 2<sup>16</sup> code points.
- surrogate pairs - are pairs of 16-bit code that together encode for a single code point 2<sup>16</sup> or greater.
- UTF-16 is variable-length encoding
  - memory varies depnding on code points used and is no longer a constant-time operation.
  - it generaly requires searching from the begginning of the string to find the nth code points.
- a code unit could be a surrogate pair or a single code unit.
- string properties and methods such as **length**, **charAt**, and **charCodeAt** all work at the level of code _units_ rather than code points.
- if you are working outside the BMP it is strongly adviced to work with code point-aware libraries
