lath.timer provides a couple of functions which should enable timing of things to be significantly easier.

the lath.timer functionality operates as a stack, whereby whenever you use the timing functions, these are pushed onto the stack and then the entire stack gets updated at once inside Update(). This means no manual messing with dt.

The basic structure of these timers are as follows - 

- Name : This is a name for your timer, it's used to store the timer inside the stack (this means each timer that may exist at the same time must have a 
         unique name)
- Current : This is the current position of the timer (for example if you were moving a value from 1 to 2 using a timer, you would start with current as 1)
- Target : This is the target value for the timer 
- Speed Multiplier : This multiplier is applied to the delta time when the timer is update ( for example if you had an animation which had a 1 second time 
                     but you want the animation to take 0.5 seconds, you would apply a multiplier of 2.) For pure timing functionality a function that 
                     facades this is provided.
- Completion Callback Function : This function is called once the timer is complete. I'm sure you can think of your own uses for this. These callback 
                                 functions are optional
- Update Callback Function : This function is called every time the timer gets updated and can contain whatever you like (think updating animations). 
                             These callback functions are optional