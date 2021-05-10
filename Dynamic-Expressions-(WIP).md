# Dynamic Expressions

**This is currently Work In Progress.**

Dynamic Expressions can be used in operation parameters as well as in variable declarations. Comments for variable declarations can be made using `//`
```
  "clickRoutine": [
    "var a = 'abcd' // sets variable a",
    "// just a comment",
    {
      "func": "SELECT"
      "property": "id"
      "value": "${a}"
    }
  ]
```

**NOTE: Expressions are case-sensitive!**

## Formal Syntax

Expressions take one of these forms:

||Syntax|Example|
--- | --- | ---
||`var <varName> = <value>`|`var a = 12`|
||`var <varName> = <operation>[ <value>][ <value>][ <value>]`|`var a = max 3 ${a}`|
||`var <varName> = <value> <operation>[ <value>][ <value>]`|`var a = ${b} == ${c}`|
||||
|`<varName>`|`<identifier>\|<identifier>.<identifier>`|`a`, `$a`, `a.0`, `a.$b`, `$a.$b`|
|`<identifier>`|series of letters and numbers which form the variable name or the index<br>each one can be prefixed by `$` which causes the actual variable name or index to be read from a variable|`a`, `$a`|
||||
|`<operation>`|a valid `operation` of the former `COMPUTE` (see [[Functions#compute]])|`+`, `==`, `substr`|
||||
|`<value>`|`null\|false\|true\|[]\|{}\|<number>\|<string>\|<variable>`|`4`, `-3.1`, `'hello world'`, `${PROPERTY parent}`|
|`<number>`|an integer or decimal|`4`, `-3.1`|
|`<string>`|a string in single quotes|`'example'`, `'new\\u00a0line'`|
||||
|`<variable>`|`${<varName>}\|${PROPERTY <identifier>[ OF <identifier>]}`|`${a}`, `${a.$b}`, `${PROPERTY parent}`|

The `<variable>` part of the expressions can be used in any string in a routine.

## Variable Declaration (Creation)
A variable is declared with the keyword "var" followed by the variable name, an optional index, the '=' sign and an expression. It is recommended to only use alphanumeric characters (including underscore or dash) for variable names:
```
var a = 2 // sets variable a to 2
var b.1 = 3 // sets index 1 of variable b to 3
var aName = 4 // sets variable aName to 4
var my_name = 5 // sets variable my_name to 5
var other-name = 6 // sets variable other-name to 5
```

The variable name or index can also be expressed using another variable:
```
var a = 'abc'
var $a = 1 // sets variable abc (defined by variable a) to 1
var b.$abc = 2 // sets index 1 (defined by variable abc) of variable b to 2
```

### Simple Expressions
A variable can be assigned to a value of most common JavaScript types:
```
var a = 1 // integer
var b = 1.05 // number
var c = null // null value
var d = 'abcd' // string (use 
var e = true // boolean
var f = [] // array (not working yet)
var g = {} // object (not working yet)
```

Variables can be set to the value of another variable. This requires the use of a special syntax (`${variable_name}`):
```
var a = 'foo'
var b = ${a} // sets b to 'foo' (value of variable a)
var c = ${a.1} // sets c to 'o' (index 1 of variable a)
```

Variables can be set to the property value of a widget. This requires the use of a special syntax (`${PROPERTY name OF 'widget_id'}`):
```
var a = ${PROPERTY x} // sets a to the x value of this widget
var b = ${PROPERTY x OF abcd} // sets a to the x value of widget with id 'abcd'
var prop_name = 'x'
var prop_widget = 'abcd'
var c = ${PROPERTY $prop_name OF $prop_widget} // sets a to the x value of widget with id 'abcd'
```

Expressions can make simple comparisons using `== / != / < / <= / > / >=`
```
var a = ${foo} == 'yes' // sets variable a to true if variable foo equals 'yes'
var b = ${small} < ${big} // sets variable a to true if variable small is less than variable big
```

Expressions can use a single common operator such as `+ / - / * / etc.` for simple computations of 2 operands
```
var a = 1 + 2 // sets variable a to 3
var b = 'read' + 'me' // sets variable b to 'readme'
var c = 100 / 2 // sets variable c to 50
var b = ${small} * ${big} // sets variable b to the product of the two variables 
```

Expressions can use a single operator keyword for advanced computations, using 1-3 operands in the form of `op1 operation op2 op3`
```
var a = 'split.me.up' split '.' // sets variable a to the array ['split', 'me', 'up']
var b = ${a.0} concat 'me' // sets variable b to 'splitme'
var c = 'hello world' substr 0 5 // sets variable c to 'hello'
```

An alternative syntax allows to put the operation keyword before the 1-3 operands, i.e. `operation op1 op2 op3`
```
var a = randomInt 2 5 // sets variable a to a random integer between 2 and 5
var b = max ${a} 4 // sets variable b to the higher of the two numbers
```

## Exception Handling
Variable names in declarations cannot use a space or some other special character
```
var my name = 'abc' // WRONG!!! (statement is ignored)
var my%name = 'abc' // WRONG!!! (statement is ignored)
```

Variable declarations require an expression
```
var a // WRONG!!! (statement is ignored)
var b = // WRONG!!! (statement is ignored)
```

Non-existant operations, variable names, properties or array indeces are substituted by a value of 1 or null
```
var a = nonexistant // a is set to 1
var b = ${nonexistant_variable_name} // b is set to 1
var c = ${PROPERTY nonexistant_property_name} // c is set to null
var d = ${PROPERTY x OF nonexistant_widget_id} // currently produces an error
var e = ${foo.999999} // e is set to 1 if variable foo does not have a valid index of 999999
var f = ${foo.bar} // f is set to 1 as bar is not a valid index
```

Operations require at least one operand
```
var a = random // WRONG!!!
var a = random 13 // produces a random value between 0 and 1
```