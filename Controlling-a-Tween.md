By default, any tween that is created is automatically started after initialization and killed upon completion (these settings can be modified via the `Defaults` class). If needed, though, a tween can be controlled manually.

### [TweenState](https://adamgraham.github.io/STween/Enums/TweenState.html)

A tween can only be in one state at any given time, as described by the `TweenState` enum.

``` swift
/// The state of a tween.
enum TweenState {

    /// The state of a tween that is brand new or has just been revived.
    case new
    /// The state of a tween that has been stopped and is no longer updating.
    case inactive
    /// The state of a tween that has been started and is currently updating.
    case active
    /// The state of a tween that is about to start but is waiting for its delay to elapse.
    case delayed
    /// The state of a tween that has been started but is paused.
    case paused
    /// The state of a tween that has been completed.
    case completed
    /// The state of a tween that has been killed.
    case killed

}
```

### [Tween](https://adamgraham.github.io/STween/Protocols/Tween.html)

A tween's current state can be retrieved from its `state` property.

``` swift
/// The tween's current state, i.e., active, paused, etc.
var state: TweenState { get }
```
``` swift
let view = UIView()
let tween = view.tween(to: .width(100.0), duration: 1.0)
print(tween.state) // TweenState.new
```

The state of a tween can be changed from calling the various state control methods defined in the `Tween` protocol. Depending on the current state of the tween, not all state control methods are successfully executed. For example, a tween cannot be started if it is already active.

``` swift
/**
 Starts the tween for updates, putting it in an `active` state from its beginning values.

 The tween can only be started if it's in a `new` or `inactive` state.

 - Returns: `true` if the tween is successfully started.
 */
@discardableResult func start() -> Bool

/**
 Stops the tween from updating, putting it in an `inactive` state.

 The tween can only be stopped if it's in an `active`, `delayed`, or `paused` state.

 - Returns: `true` if the tween is successfully stopped.
 */
@discardableResult func stop() -> Bool

/**
 Stops the tween, then immediately starts it over again.

 The tween can only be restarted if it's *not* in a `killed` state.

 - Returns: `true` if the tween is successfully restarted.
 */
@discardableResult func restart() -> Bool

/**
 Pauses the tween, maintaining its current progress.

 The tween can only be paused if it's in an `active` or `delayed` state.

 - Returns: `true` if the tween is successfully paused.
 */
@discardableResult func pause() -> Bool

/**
 Resumes the tween, continuing where it left off before being paused.

 The tween can only be resumed if it's in a `paused` state.

 - Returns: `true` if the tween is successfully resumed.
 */
@discardableResult func resume() -> Bool

/**
 Completes updates on the tween, jumping to its ending values if not already there.

 The tween can only be completed if it's *not* already in a `complete` state and not in a
 `killed` state. The tween will automatically be killed if `Defaults.autoKillCompletedTweens`
 is `true`.

 - Returns: `true` if the tween is successfully completed.
 */
@discardableResult func complete() -> Bool

/**
 Kills the tween in place, haulting at its current values, and removes it from `Tweener`'s
 list of tracked tweens.

 The tween can only be killed if it's *not* already in a `killed` state.

 - Returns: `true` if the tween is successfully killed.
 */
@discardableResult func kill() -> Bool

/**
 Revives the tween, putting it in a `new` state, and re-adds it to `Tweener`'s list of tracked
 tweens.

 The tween can only be revived if it's in a `killed` state.

 - Returns: `true` if the tween is successfully revived.
 */
@discardableResult func revive() -> Bool
```

``` swift
Defaults.autoStartTweens = false
Defaults.autoKillCompletedTweens = true

let view = UIView()
let tween = view.tween(to: .width(100.0), duration: 1.0)

tween.start()     // state becomes `active`
tween.pause()     // state becomes `paused`
tween.resume()    // state becomes `active`
tween.stop()      // state becomes `inactive`
tween.restart()   // state becomes `active`
tween.complete()  // state becomes `completed`, then `killed`
tween.revive()    // state becomes `new`
tween.kill()      // state becomes `killed`
```

### [Tweener](https://adamgraham.github.io/STween/Classes/Tweener.html)

When a tween is initialized or revived, it is added to the list of tracked tweens managed by the `Tweener` class. However, when a tween is killed it is removed from the list. If you are looking to alter the state of all tracked tweens at the same time, you can use the global state control methods defined in the `Tweener` class.

``` swift
/// Invokes `start` on all currently tracked tweens.
func startAll()

/// Invokes `stop` on all currently tracked tweens.
func stopAll()

/// Invokes `stop` on all currently tracked tweens.
func restartAll()

/// Invokes `pause` on all currently tracked tweens.
func pauseAll()

/// Invokes `resume` on all currently tracked tweens.
func resumeAll()

/// Invokes `complete` on all currently tracked tweens.
func completeAll()

/// Invokes `kill` on all currently tracked tweens.
func killAll()
```

``` swift
Tweener.default.startAll()
Tweener.default.stopAll()
Tweener.default.restartAll()
Tweener.default.pauseAll()
Tweener.default.resumeAll()
Tweener.default.completeAll()
Tweener.default.killAll()
```