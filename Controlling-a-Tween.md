By default, any Tween that is created is automatically started after initialization and killed upon completion (these settings can be modified via the `STween.Defaults` class). If needed, though, a Tween can be manually controlled.

### STween.TweenState

A single `Tween` object can only be in one state at any given time, as described by the `STween.TweenState` enum.

``` swift
/// An enum to describe the state of a `Tween`.
public enum TweenState {

    /// A case to denote a `Tween` is brand new or freshly reset.
    case new
    /// A case to denote a `Tween` has not been started, but is not new.
    case inactive
    /// A case to denote a `Tween` has been started and is updating.
    case active
    /// A case to denote a `Tween` is about to start, but is waiting for its delay to finish.
    case delayed
    /// A case to denote a `Tween` has been started but is paused.
    case paused
    /// A case to denote a `Tween` has been completed.
    case completed
    /// A case to denote a `Tween` has been killed.
    case killed

}
```

### STween.TweenStateChange

The `STween.TweenStateChange` enum describes the state change methods that can be invoked on a `Tween` object.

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

### STween.Tween: invoke(_:)

Finally, to actually invoke a state change on a `Tween` object, use the `invoke` method in conjunction with the enums defined above. Take note that a Tween cannot always go from one state to any other. For example, if a Tween is *not* in the `.active` state, an `.update` state change cannot be invoked on it. The `invoke` method returns a `Bool` indicating if the state change was successful.

``` swift
/**
 A method to invoke a change of state on `self`.

 - Parameters:
    - stateChange: The change of state to be invoked on `self`.

 - Returns: `true` if the state of `self` is changed successfully.
 */
@discardableResult func invoke(_ stateChange: TweenStateChange) -> Bool
```

### STween.Tweener: invokeStateChangeOnAllTweens(_:)

Additionally, a state change can be invoked globally on all tracked Tweens via the `STween.Tweener` class.

``` swift
/**
 A method to invoke a change of state on all tracked tweens. An optional
 callback will be invoked after all the tweens have changed state.

 - Parameters:
    - stateChange: The change of state to be invoked on each tween.
    - completion: An optional callback invoked after all the tweens have
                  changed state.
 */
public static func invokeStateChangeOnAllTweens(_ stateChange: TweenStateChange, completion: Callback? = nil) {
```

### Examples

``` swift
Defaults.autoStartTweens = false
Defaults.autoKillCompletedTweens = true

let view = UIView()
let tween = view.tween(to: .width(100.0), duration: 1.0)

tween.invoke(.start)    // state becomes active
tween.invoke(.pause)    // state becomes paused
tween.invoke(.resume)   // state becomes active
tween.invoke(.update)   // state remains active
tween.invoke(.stop)     // state becomes inactive
tween.invoke(.restart)  // state becomes active
tween.invoke(.complete) // state becomes completed, then killed
tween.invoke(.reset)    // state becomes new
tween.invoke(.kill)     // state becomes killed

Tweener.invokeStateChangeOnAllTweens(.kill)
```

Note that when a Tween is initialized or reset, it is added to the list of tracked Tweens managed by `STween.Tweener`. However, when a Tween is killed it is removed from the list.