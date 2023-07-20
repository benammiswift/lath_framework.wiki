One of the functions that lath provides, is the ability to register updates which update less often than every time.

This is intended to boost script efficiency by allowing checks for less important items to happen less often.

# Functions :

## lath.registerUpdate()

this function is the main function which you will interact with to use this component of the framework. This registers an update with a time threshold and a function to call. These updates are held and the delta time accrued until it passes the threshold and then the function is called and the cycle begins again.

usage : `lath.registerUpdate( timeThreshold, callback);`

arguments : 

* timeThreshold : This is the time above which the update is called
* callback : This is your update function for this variable update, it is called with a single argument containing the delta time 