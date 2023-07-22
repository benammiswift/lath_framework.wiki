lath.timer provides a couple of functions which should enable timing of things to be significantly easier.

the lath.timer functionality operates as a stack, whereby whenever you use the timing functions, these are pushed onto the stack and then the entire stack gets updated at once inside Update(). This means no manual messing with dt.

The basic structure of these timers are as follows - 

- **Name** : This is a name for your timer, it's used to store the timer inside the stack (this means each timer that may exist at the same time must have a 
         unique name)
- **Current **: This is the current position of the timer (for example if you were moving a value from 1 to 2 using a timer, you would start with current as 1)
- **Target** : This is the target value for the timer 
- **Speed Multiplier** : This multiplier is applied to the delta time when the timer is update ( for example if you had an animation which had a 1 second time 
                     but you want the animation to take 0.5 seconds, you would apply a multiplier of 2.) For pure timing functionality a function that 
                     facades this is provided.
- **Completion Callback Function** : This function is called once the timer is complete. I'm sure you can think of your own uses for this. These callback 
                                 functions are optional
- **Update Callback Function **: This function is called every time the timer gets updated and can contain whatever you like (think updating animations). 
                             These callback functions are optional


# **Functions :**

**Note** : For functions which have the optional callbacks, if you wish to use the UpdateCallback but not the completionCallback, simply pass nil as the argument for completionCallback. To miss off updateCallback, this argument can simply not be included in your function call

## **lath.timer.setTimeout()**

This function provides a simpler facade to the core timer functionality and is intended to operate like Javascript's SetTimeout function. It is intended to be used for timing and not really anything which doesn't operate in realtime (needs a multiplier).

usage : `lath.timer.setTimeout(name, timeout, completionCallback, updateCallback)`

arguments : 

- **name** : This is a name for your timer, this must be unique as identically named timers will overwrite each other
- **timeout** : This is the duration of the timer until the completion callback is called
- **completionCallback** : A function to be called upon the timeout's completion (optional)
- **updateCallback** : A function which is called on every update throughout the timer's lifecycle (optional)

## **lath.timer.push()**

This is the big function with the full timer functionality, this is intended to be used for things such as driving animations where the range may not necessarily be range that marries up with realtime. As with the example given above, if you need to drive an animation whose TS animation length doesn't match the real world animation length, then this function is what you need.

usage : `lath.timer.push (name, current, target, speedMultiplier, completionCallback, updateCallback)`

arguments : 

- **name** : This is a name for your timer, this must be unique as identically named timers will overwrite each other
- **current** : This is the starting value for your timer and the value which is updated as it moves towards it's target
- **target** : This is the target of the timer, the current will move towards it according to deltatime * speedMultiplier
- **speedMultiplier** : This is multiplied with the delta time in update every time the timer is updated
- **completionCallback** : A function to be called upon the timeout's completion (optional)
- **updateCallback** : A function which is called on every update throughout the timer's lifecycle (optional)


