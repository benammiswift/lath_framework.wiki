# How lath handles the Update() function

as lath is a framework that requires heavily on update, lath defines the Update() function as provided
by the DTG Lua Scripting API. Therefore you **should not** define your own Update() function as you will
breaks lath's functionality.

Instead lath will call a new update function named lath.update()

This function is not defined and so it's up to you to define this function and do what you wish with it.

This can just be defined with your regular `function lath.update( deltaTime)` syntax

## Usage when extending an existing script

If you intend to use lath in a project which requires in the script of an existing train, it's important to
get the order correct to avoid behaviours. Follow these steps;

1. Ensure you import the original scripts at the top if your file using `require()`
2. Reassign any functions from the original script directly below the `require()`. for example `oldUpdate = Update`
3. Require in lath using `require()` **below** these reassignments. This ensures that you have stored the original script's Update() function somewhere else before lath overwrites Update() with it's own

# Other functions that lath will define itself

The details of these functions are in their respective pages as below

* `OnControlValueChange()` : This function is defined by `lath.event` . See that function's page for further details
* `OnSave()` : This function is defined by `lath.persist` . See that function's page for further details
* `OnResume()` : This function is defined by `lath.persist` . See that function's page for further details