# Complete overhaul of COMPUTE and applyVariables
Pull Request: [#307](https://github.com/ArnoldSmith86/virtualtabletop/pull/307)

The COMPUTE operation as well as the `applyVariables` parameter are removed and replaced by a new format that is very compact as well as easier to read and write. The RANDOM operation is replaced by the `randInt`function which behaves identically.

```JS
  "var a = 2 + 2 // simple compute for variable a",
  "var r = randInt 1 ${myLimit} // compute with randInt function using a variable",
{
  "func": "LABEL",
  "label": "abcd",
  "value": "hello ${playerName}"
},
  "var difference = ${PROPERTY y of widgetId} - ${PROPERTY y} // compute with two properties, one of them of another widget"
```

See [[Dynamic Expressions]] for further details

# Collections for MOVE and MOVEXY
[Pull Request #373](https://github.com/ArnoldSmith86/virtualtabletop/pull/373)

This allows the use of the `collection` parameter as an alternative to the `holder` parameter and is part of an on-going effort to support collections in all operations.

# Card properties include properties of active face
[Pull Request #348](https://github.com/ArnoldSmith86/virtualtabletop/pull/348)

This allows to make use of properties in faceTemplates of cards, so you can for instance get a specific property for the currently active face of a Card. Also, this allows to set the `enlarge` property to true for the front and false for the back side of a card, so only the card front side gets enlarged on hover.

# Piles are no longer widgets
[Pull Request #174](https://github.com/ArnoldSmith86/virtualtabletop/pull/174)

This removes piles from the widget hierarchy and instead puts a property pile with the same value to each widget within a pile. It also introduces new widget properties:
```
      allowPiles: true, // set to false on a holder would prevent piles inside the holder
      pile: null,       // the reference to the pile
      pilesWith: null,  // cards have this set to { type: 'card' } and it can be used to make other things pileable
      pileOptions: {    // also "css" to customize the handle
        xOffset: 10,
        yOffset: 10
      }
```

# New section on computations

## COMPUTATIONS

These functions perform various computations with the given operands. The `operation` is one of the functions listed below. There up to three operands, each of which may in general be a number, a string, or an array. Any missing required operand defaults to 1.
Operations accepting a single parameter should be written

  `operation` _operand1_
  
Operations accepting two or three parameters may be written either as 

  _operand1_ `operation` _operand2_ _[operand3]_ 

or as 

  `operation` _operand1_ _operand2_ _[operand3]_.

### Mathematical Functions and Constants

<details>
<summary>Basic math</summary>  

These operations work with numbers only, except for addition. Otherwise, if the operands contain a string, the result is 0:
- `+` (Addition):  Returns _operand1 + operand2_. If the operands are strings, they will be concatenated   
- `-` (Subtraction): Returns _operand1 - operand2_.
- `*` (Multiplication): Returns _operand1 * operand2_.
- `**` (Exponentiation): Returns _operand1^operand2_.
- `/` (Division): Returns _operand1/operand2_.
- `%` (Remainder): Returns the integer remainder of dividing operand1 by operand2  
</details>

<details>
<summary>Advanced mathematical functions</summary>
These operations work with numbers only.
  
- `abs`: Returns absolute value of operand1
- `cbrt`: Returns cube root of operand1
- `ceil`: Returns the smallest integer greater than or equal to operand1
- `cos`: Returns the cosine of operand1
- `exp`: Returns E**operand1, where E is Euler's constant (approximately 2.718, the base of the natural logarithm)
- `floor`: Returns the largest integer less than or equal to operand1
- `hypot`: Returns the square root of the sum of the squares of operand1 and operand2
- `log`: Returns the natural logarithm of operand1
- `log10`: Returns the base-10 logarithm of operand1
- `log2`: Returns the base-2 logarithm of operand1
- `max`: Returns the larger of operand1 and operand2
- `min`: Returns the smaller of operand1 and operand2
- `pow`: Returns base operand1 to the exponent power operand2 (operand1 ** operand2)
- `round`: Returns the value  of operand1 rounded to the nearest integer
- `sign`: Returns the sign  of operand1 (possible values are 1, 0, -1)
- `sin`: Returns the sine of operand1
- `sqrt`: Returns the positive square root of operand1
- `tan`: Returns the tangent of operand1
- `trunc`: Returns the integer portion of operand1 after removing fractions
</details>

<details>
<summary>Randomization</summary> 

- `randInt`: Returns a random integer in range between (and including) minimum of operand1 and maximum of operand2.
- `randRange`: Returns random integer in range between (and including) minimum of operand1 and maximum of operand2, but the maximum endpoint is excluded. Also, optionally, use operand3 to limit the return to a step increment (such as 2, 5, etc.)
- `random`: Returns a random number between 0 and 1. This does not use operands.

  For additional information, see

  <https://www.w3schools.com/python/ref_random_randint.asp>  
  <https://www.w3schools.com/python/ref_random_randrange.asp>
  
</details>

<details>
  <summary>Constants</summary>

These operations return a numeric constant and do not use any operands:
  
- `E`: Euler's constant (~2.71828)
- `LN10`: Natural logarithm of 10 (~2.30259)
- `LN2`: Natural logarithm of 2 (~0.69315)
- `LOG10E`: Base-10 logarithm of E (~0.43429)
- `LOG2E`: Base-2 logarithm of E (~1.44270)
- `PI`: Returns the ratio of a circle's circumference to its diameter (~3.14159)
- `SQRT1_2`: Returns the square root of 1/2, or one half the square root of 2 (~0.70711)
- `SQRT2`: Returns the square root of 2 (~1.41421)

</details>

<details>
<summary>Formatting operations</summary>
  
- `parseFloat`: Returns a floating point number given a string in operand1 (used to convert something like ".7" to 0.7) 
- `toFixed`: Takes the number in operand1 and limits the number of decimal places to the number in operand2

  For additional information 

  <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseFloat>  
  <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed>
  
</details>

<details>
<summary>For additional information  </summary>

  <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math>

  or

  <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators>
</details>
  
### Comparison Operations
  <details>
<summary>Alphanumeric Comparison</summary>  

These operations work with numbers and strings. In the case of strings, the ordering used is lexical ordering with Unicode values:
    
- `<` (Less than): Returns true if operand1 is less than operand2
- `<=` (Less than or equal): Returns true if operand1 is less than or equal to operand2
- `==` (Equal): Returns true if operand1 and operand2 are equal
- `!=` (Not equal): Returns true if operand1 and operand2 are not equal
- `>=` (Greater than or equal): Returns true if operand1 is greater than or equal to operand2
- `>` (Greater than): Returns true if operand1 is greater than operand2
</details>

<details>
<summary>Logical Comparison</summary>    

These operations work with numbers and strings:
  
- `&&` (Logical AND): Returns true if both operand1 and operand2 are true
- `||` (Logical OR): Returns true if either operand1 or operand2 is true
- `!` (Logical NOT): Inverts the truthiness of operand1. Returns true if operand1 can not be converted to true
</details>

<details>
<summary>For additional information  </summary>
  
  <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators>
</details>
  

### String Operations  

Note that the first character in a string has index 0.
  <details>
    <summary> Creating strings</summary>
    
- `concat`: Combines the text of operand1 and operand2 and returns a new string
- `padEnd`: Returns a string consisting of operand1 and if the string length is less than operand2, then adds spaces at the end to make the string the length of operand2
- `padStart`:  Returns a string consisting of operand1 and if the string length is less than operand2, then adds spaces at the start to make the string the length of operand2
- `repeat`: Takes operand1 and repeats it operand2 number of times and returns a new string
- `split`: Takes operand2 and uses it to split operand1 into an array of strings split at each point where operand2 occurs
- `slice`: Returns a new string consisting of the characters in operand1 starting at the index position of operand2 and through the index position in operand3
- `substr`: Returns a new string consisting of the characters in operand1 starting at the index position of operand2 and continuing for the number of characters in operand3
  </details>
    
<details>
    <summary> Querying strings and selecting parts of strings</summary>
  
- `charAt`: Returns the character in operand1 at index position operand2
- `charCodeAt`: Returns a number (UTF-16 code unit value) in operand1 at index position operand2
- `codePointAt`: Returns a nonnegative integer that is the code point value of the UTL-16 encoded code point in operand1 at position operand2 
- `endsWith`: Returns true if operand1 ends with the string in operand2
- `includes`: Returns true if operand1 contains the string in operand2
- `indexOf`: Searches operand1 and returns the first index position of the string in operand2; returns -1 if not found
- `lastIndexOf`: Searches operand1 and returns the last index position of the string in operand2; returns -1 if not found
- `length`: Returns an integer reflecting the length of the string operand1; empty strings have length 0. Note: if the string contains uncommon UTF-16 characters, the length may not match the actual number of characters in the string as some uncommon ones use up two length units.
- `localeCompare`: Compares operand1 with operand2 and returns a negative number if operand2 comes before operand1 alphabetically, returns a positive number if operand2 is before operand1, and 0 if they are the same
- `match`: Searches operand1 for the string in operand2 and returns the result as an array consisting of operand2, or null if no match was found
- `search`: Searches operand1 for the first occurrence of the string in operand2 and returns the index position, or -1 if no match was found
- `startsWith`: Returns true if operand1 starts with the string in operand2

  </details>
  
<details>
  <summary> Modifying strings </summary>
  
- `toLocaleLowerCase`: Converts operand1 to lower case with respect to current locale settings
- `toLocaleUpperCase`: Converts operand1 to uper case with respect to current locale settings
- `toLowerCase`: Converts operand1 to lower case
- `toUpperCase`: Converts operand1 to upper case
- `trim`: Removes whitespace from the beginning and end of operand1
- `trimEnd`: Removes whitespace from the end of operand1
- `trimStart`: Removes whitespace from the beginning of operand1
- `replace`: Searches operand1 for the first occurrence of the string in operand2 and replaces it with the string in operand3
- `replaceAll`: Searches operand1 for all occurrences of the string in operand2 and replaces them with the string in operand3

  </details>
  

<details>
<summary>For additional information  </summary>

  <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String>
</details>

### Array Operations
  <details>
    <summary> Creating arrays</summary>
    
- `from`: Builds an array from the list of strings in operand1
- `reverse`: Returns a new array after reversing the order of the elements of the array in operand1 (first becomes last, last becomes first)
- `sort`: Returns a new array after sorting the elements of the array in operand1 lexically
- `concatArray`: Takes the array (or string) in operand1, appends the array (or string) in operand2 and returns a new array. If both operands are simply strings, then the result is a concatenated string and not an array
- `slice`: Returns a new array consisting of the elements of the array in operand1 from index position operand2 to index position operand3
  </details>
    
<details>
<summary> Querying arrays and selecting parts of arrays</summary>
  
- `isArray`: Returns true if operand1 is an array; even if the array is empty, this will still return as true
- `length`: Returns the number of elements in an array
- `getIndex`: Returns the element in the array in operand1 at index position operand2
- `includes`: Returns true if the array in operand1 contains the string in operand2
- `indexOf`: Returns the first index number of the array in operand1 that contains the string in operand2, or -1 if no match
- `join`: Returns a string by joining all elements of the array in operand1 with the connector (such as a comma) in operand2
- `lastIndexOf`: Returns the last index number of the array in operand1 that contains the string in operand2, or -1 if no match
  </details>
  
<details>
  <summary> Modifying arrays</summary>
  
- `pop`: Removes the last element of the array in operand1 and returns that element
- `shift`: Removes the first element of the array in operand1 and returns that element
  </details>
  


<details>
<summary>Operands Plus Variable  </summary>    

These operations work only with a pre-existing variable that contains an array. Unlike most other operations that use operand2 to influence operand1, for these operations, you use the operands to influence the "variable" parameter in COMPUTE. There will be an error if variable does not already contain an array. The functions `push` and `unshift` use only operand1 whereas `setIndex` uses both operand1 and operand2.

- `push`: Adds the string in operand1 as the last element in the array in variable
- `unshift`: Adds the string in operand1 as the first element in the array in variable
- `setIndex`: Adds the string in operand2 as the nth (operand1) element in the array in variable. If the number in operand1 is larger than the existing length, then null elements will be added between the end of the initial array and the new array created by inserting operand2.
  
Here is an example of the use of these functions:
  
  - `"var wordArray = push ${str}"` appends the value in `str` as the last element of the array in `wordArray`
  
  - `"var wordArray = unshift ${str}"` prepends the value in `str` as the first element of the array in `wordArray`
  
  - `"var wordArray = setIndex ${pos1} ${str}"` inserts the value in `str` as the `pos1`th element of the array in `wordArray`, moving all subsequent elements down


</details>

<details>
<summary>For additional information  </summary>

  <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array>
</details>