as lath is a framework that requires heavily on update, lath defines the Update() function as provided
by the DTG Lua Scripting API. Therefore you **should not** define your own Update() function as you will
breaks lath's functionality.

Instead lath will call a new update function named lath.update()

This function is not defined and so it's up to you to define this function and do what you wish with it.

This can just be defined with your regular `function lath.update( deltaTime)` syntax