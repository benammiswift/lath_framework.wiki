This function aims to transform Train Simulator's OnControlValueChange into a more traditional event handler. This is done by, similar to `Update()`, defining the base Train Simulator function to add functionality. 

This means that you **should not** define your own `OnControlValueChange()` if you wish to use this functionality. This does raise the fact that if you wish to disable this particular function, then you can just define `OnControlValueChange()` should you wish to use this in it's more traditional form.

## Callback Structure

The event handler works around registering a callback function, this is then called by the event handler when the registered control changes.

example call : `callback(name, index, value)`

arguments : 
* **name** - This is the name of the control value as given by `OnControlValueChange()`
* **index** - This is the index of the control value as given by `OnControlValueChange()`
* **value** - This is the value of the control value as given by `OnControlValueChange()`

This argument structure was kept for if you wished to register the same callback to multiple control values, for example if you were writing code for an AWS system, you may wish to write a callback event handler to handle all the controls that the AWS needs rather than a function per event.

# Functions : 

## lath.event.register()

This function registers handler with an event name to a control value.
 
usage : `lath.event.register(control, event, handler)`

arguments : 
* **control** : this is the name of the control value you wish to attach this event to.
* **event** : this is the name of the event you are attaching, these must be unique as they overwrite each other but they can be anything you like really.
* **handler** : this is your callback handler function and will be passed args `(name, index, value)` when called.

## lath.event.deregister()

This function deregisters the named event from the control value, if this event being removed leaves the control with no events, there will also be cleanup to remove the data storage for this control.

usage : `lath.event.deregister(control, event)`

arguments : 
* **control** : this is the name of the control value you wish to deregister this event from.
* **event** : this is the name of the event you are deregistering.

## lath.event.deregisterAll()

This function deregisters all the events from a control value, deleting the data structure used to store the events

usage : `lath.event.deregisterAll(control)`

arguments : 
* **control** : this is the name of the control value you wish to deregister all the events from.
