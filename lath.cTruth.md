this is a very simple module that aims to solve one of my grievances coming to lua from C and C-like languages. This is truthiness or how C casts different values to boolean. For example in C, the number `0` will get cast to `false`, but in lua this gets cast to `true` and `0` is a valid `number` data type.

As such this function allows you to cast to boolean in the same ways as C. 

This idea could be extended to encompass the truthiness style of other languages if people want that feature.

# Functions : 

## lath.cTruth()

usage : `returnVal = lath.cTruth(value)`

arguments : 
* **value** : This is your input value which you wish to cast to a boolean

returns : 
* **returnVal** : This is the returned boolean value