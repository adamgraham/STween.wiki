There are a few properties that can be modified once a tween has been created, as defined in the `Tween` protocol. Generally these properties should be modified before the animation is started, otherwise undesired behaviors may result if modified while the animation is active. To see how to modify a tween's state, see the page on [Controlling a Tween](https://github.com/adamgraham/STween/wiki/Controlling-a-Tween).

### [Tween](https://adamgraham.github.io/STween/Protocols/Tween.html)

``` swift
/// The `Ease` used to interpolate values.
var ease: Ease { get set }
```

``` swift
/// The state of animating *to* the target property values (`false`) or
/// *from* the target property values (`true`).
///
/// Assigning this will not take effect until the tween is started. If the tween
/// has already been started, it must be restarted before taking effect.
var reversed: Bool { get set }
```

``` swift
/// The amount of seconds before the tween starts updating after being started.
///
/// Assigning this will not take effect until the tween is started. If the tween
/// has already been started, it must be restarted before taking effect.
var delay: TimeInterval { get set }
```

``` swift
/// The amount of seconds the tween takes to complete.
///
/// Assigning this while the tween is active may cause undesired behavior.
var duration: TimeInterval { get set }
```

``` swift
let view = UIView()
let tween = view.tween(to: .width(100.0), duration: 1.0)
tween.reversed = true
tween.ease = .backIn
tween.delay = 0.5
```

### Property Chaining

Another way of assigning properties on a tween is to use query method chaining, an extension provided to the `Tween` protocol. This allows multiple properties to be set on the tween in a simple and readable way without having to store the tween in a variable.
``` swift
/// Assigns a value to the `ease` property of the tween and returns it
/// for additional method chaining.
@discardableResult func set(ease: Ease) -> Tween
```
``` swift
/// Assigns a value to the `delay` property of the tween and returns it
/// for additional method chaining.
@discardableResult func set(delay: TimeInterval) -> Tween
```
``` swift
/// Assigns a value to the `duration` property of the tween and returns it
/// for additional method chaining.
@discardableResult func set(duration: TimeInterval) -> Tween
```
``` swift
/// Assigns a value to the `reversed` property of the tween and returns it
/// for additional method chaining.
@discardableResult func set(reversed: Bool) -> Tween
```
``` swift
let view = UIView()
view.tween(to: .width(100.0), duration: 1.0)
    .set(ease: .backIn)
    .set(delay: 0.5)
```