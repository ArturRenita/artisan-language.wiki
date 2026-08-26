### Comments
Comments are ignored by the compiler, they are used by the programmer to add explanation/context to a certain piece of code.\
In Artisan, there are two kinds of comments, **single-line** comments and **multi-line** comments, each with their own notation:

**single-line** - must start with `#` and span until a new line is inserted\
**multi-line**  - must start with `##` and and span up until the next `##`, failure to enclose a multi-line comment will result in a compiler error

```
Example:
   # this is a single line comment
   # using # in single line comments is permitted

   ## this is a 
      multi-line comment,
      use of # is permitted,
      unless two # are adjacent to one another
      which would mark the end of the multi-line comment
      like this ##
```
### Identifiers
An identifier is considered any sequence of letters and numbers that must start with `A-Z` or `a-z` or `_` and continue with `0-9` or `A-Z` or `a-z` or `_` up until a space is encountered. They are used to give names to variables, type declarations and functions for the user to later reference in the program. 

```
Example:
    name fee400 Gold_Bar Vector3D # those are all valid identifiers
    1name 3D_Vector               # those are invalid identifiers, because they start with a number rather than a letter or _
```
### Literals
Literals are a textual representation of values written by the user to in the program's source code.
They come in different forms and notations:

**plain numbers** - if it starts with `0`, then no other numbers are allowed to follow it. Otherwise, if it starts with `1-9` then numbers can be added indefinitely, up until a space or symbol. Usage of `_` inside a number is permitted to make large literals more readable. If a letter is met at the end of a number, the compiler will issue an error.

**floating-point numbers** - represents decimal numbers. If it starts with `0`, then it must immediately be followed with `.` to be considered a floating point number. Otherwise, if it starts with `1-9` same rules apply as plain numbers, it must contain a `.` to be considered a floating-point number. Usage of `_` inside a floating-point number is permitted to make large literals more readable.

**control codes** - those are special sequences of text that represent the C0 and C1 control code sets ([See Wikipedia Article](https://en.wikipedia.org/wiki/C0_and_C1_control_codes)) and resolve to a 8bit number. They must be enclosed in `'` and must match the abbreviation of the control code **exactly**, otherwise the compiler will issue and error. If the user wishes to refer to a single quote `'` instead of a control code, writing `''` will accomplish that task.

**strings** - those are sequences of text that represent the message itself and resolve to an array of 8bit numbers. They must be enclosed in `"`. If the use wishes to refer to a double quote `"` in or outside the string, then writing `""` will accomplish that task. Inclusion of control codes in strings is permitted, following the control code notation rules.
> Strings in Artisan, unlike in C, are not NULL terminated, the used must manually insert a 'NUL' at the end of a string to consider it NULL terminated

**binary literals** - represent numbers in base 2. Must start with the `0b` or `0B` prefix and be followed by `0` or `1` indefinitely, up until a space or symbol. Usage of `_` inside a binary is permitted to make large literals more readable.

**octal literals** - represent numbers in base 8. Must start with the `0o` or `0O` prefix and be followed by `0-7` indefinitely, up until a space or symbol. Usage of `_` inside an octal is permitted to make large literals more readable.

**hexadecimal literals** - represent numbers in base 16. Must start with `0x` or `0X` prefix and contain `0-9` or `A-F` or `a-f` indefinitely, up until a space or symbol. Usage of `_` inside a hexadecimal is permitted to make large literals more readable.

```
Example:
   0   379   3_7_9    # those are all valid numbers
   0379        # this is an invalid number

   0.0   37.9   3.7_9    # those are all valid floating-point numbers
   3.7.9          # this is an invalid floating-point number

   'NUL' # this is a valid control code, which resolves to 0
   'LF'  # this is a valid control code, which resolves to 10
   ''    # this resolves to '
   'nul' # this is an invalid control code
   'N_UL'# this is and invalid control code
   '     # this is an non terminated control code, flagged by the compiler as an error

   "this is a valid string"
   "this is a string with ""double quotes"" inside"
   "this is a string with 'LF' control code inside"
   "this is a string with ''single quote'' inside"
   "this is a NULL terminated string'NUL'"
   "this in an non terminated string, flagged by the compiler as an error

   0b0011   0B11_00   # those are all valid binary literals
   0o3737   0O37_37   # those are all valid octal literals
   0x0379   0X03_79   # tose are all valid hexadecimal literals

   0b012  0B    # those are all invalid binary literals
   0o379A 0O    # those are all invalid octal literals
   0x12AK 0X    # those are all invalid hexadecimal literals
```