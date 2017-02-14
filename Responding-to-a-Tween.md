Every time a `Tween` object changes state, an event callback is invoked. These callbacks allow for custom behaviors to occur during the various states of a Tween's lifecycle.

### STween.Tween

Three callback methods defined in the `STween.Tween` protocol allow for an easy way to respond to and manage a Tween's state events.

``` swift
/**
 A method to retrieve the callback assigned to a change of state.

 - Parameters:
    - stateChange: The change of state from which a callback will be
                   retrieved.
     
 - Returns: The callback retrieved from the `stateChange`.
 */
func callback(get stateChange: TweenStateChange) -> Callback?
```
``` swift
/**
 A method to assign a callback to a change of state.

 - Parameters:
    - stateChange: The change of state to which a callback will be
                   assigned.
    - value: The callback to be assigned to the `stateChange`.
 */
func callback(set stateChange: TweenStateChange, value: Callback?)
```
``` swift
/**
 A method to unassign the callback assigned to a change of state.

 - Parameters:
    - stateChange: The change of state from which a callback will be
                   unassigned.
 */
func callback(clear stateChange: TweenStateChange)
```

### STween.TweenStateChange

The above methods work in conjunction with the `STween.TweenStateChange` enum. Every `Tween` stores an event callback closure for each of the enum cases described below.

``` swift
/// An enum to describe a change of state method of a `Tween`.
public enum TweenStateChange {

    /// A case to denote a method to start a `Tween`.
    case start
    /// A case to denote a method to stop a `Tween`.
    case stop
    /// A case to denote a method to restart a `Tween`.
    case restart
    /// A case to denote a method to pause a `Tween`.
    case pause
    /// A case to denote a method to resume a `Tween`.
    case resume
    /// A case to denote a method to complete a `Tween`.
    case complete
    /// A case to denote a method to kill a `Tween`.
    case kill
    /// A case to denote a method to reset a `Tween`.
    case reset
    /// A case to denote a method to update a `Tween`.
    case update

}
```

### Examples

The three most common callback events are `.complete`, `.kill`, and `.update`, but any of the state change methods can be responded to. Every Tween creation method offers an optional parameter to automatically set the newly created Tween's `.complete` callback, as illustrated below. Note: the examples below use Swift's trailing closure syntax.

``` swift
let view = UIView()

// animate the view's width and height to 100.0
let size = CGSize(width: 100.0, height: 100.0)
let tween = view.tween(to: .size(size), duration: 1.0) {
    // upon completion of the animation, print the view's frame.size
    print(view.frame.size)
}

// relayout the view every update cycle to see the change in size
tween.callback(set: .update) {
    view.layoutIfNeeded()
}
```