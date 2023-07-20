lath now provides a simple and unified way to parse arguments from the RailVehicle number.

This system requires absolutely no registering, it will just parse any valid arguments and produce a table of them.

Example of valid arguments inside the RV Number:

`|arg1=200`

The default delimiter for lath.rvParse is the `|` pipe character, the delimiter can be overridden but this isn't recommended. Then `arg1` is the argument name, The `=` is then required and the argument value is placed after it. As stated above, the arguments are all parsed, you dont need to specifically look for an argument.

This example argument would return a table structurally identical this : `{ ['arg1'] = 200,}`

# Functions : 

## lath.rvParse.parse()

This is the main function for this functionality, it returns a table of the parsed arguments with the argument name as the string index and the value stored inside it as a number (where possible) or string.

Usage : `return = lath.rvParse.parse()`

Return : Returns a table containing the parsed arguments with the argument name as the string index and the value stored inside it as a number (where possible) or string.