Once a Tween has been created there are a few properties that can be modified on it, as defined in the `STween.Tween` protocol. Usually these properties should be modified before the `Tween` object is started, otherwise undesired behaviors can result if modified while the Tween is active. To see how to modify a Tween's state, see the page on [Controlling a Tween](https://github.com/adamgraham/STween/wiki/Controlling-a-Tween).

### STween.Tween

``` swift
/// The `Ease` represented by `self`.
var ease: Ease { get set }
```

``` swift
/// The state of `self` animating *to* the target property values (`false`) or
/// *from* the target property values (`true`).
///
/// **Note:** Has no effect once `self` is started.
var reversed: Bool { get set }
```

``` swift
/// The amount of time, in seconds, before `self` starts updating after
/// starting.
///
/// **Note:** Assigning has no effect once `self` is started.
var delay: TimeInterval { get set }
```

``` swift
/// The total amount of time, in seconds, `self` is set to run.
///
/// **Note:** Assigning while `self` is active may cause undesired behavior.
var duration: TimeInterval { get set }
```

### Examples

``` swift
let view = UIView()
let tween = view.tween(to: .width(100.0), duration: 1.0)
tween.reversed = true
tween.ease = .backIn
tween.delay = 0.5
```