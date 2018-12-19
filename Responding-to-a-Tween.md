Every time a tween changes state, an event callback is invoked. These callbacks allow for custom behaviors to occur during the various states of a tween's lifecycle.
``` swift
typealias Callback = (Tween) -> Void
```

### [Tween](https://adamgraham.github.io/STween/Protocols/Tween.html)

Each of the state control methods defined in the `Tween` protocol have an associated callback property that can be assigned. These properties allow for an easy way to respond to and manage a tween's state events.

``` swift
var onUpdate: Callback? { get set }
var onStart: Callback? { get set }
var onStop: Callback? { get set }
var onRestart: Callback? { get set }
var onPause: Callback? { get set }
var onResume: Callback? { get set }
var onComplete: Callback? { get set }
var onKill: Callback? { get set }
var onRevive: Callback? { get set }
```

The three most common callback events are `onComplete`, `onKill`, and `onUpdate`, but any of the state changes can be responded to.

``` swift
let view = UIView()

let tween = view.tween(to: [.width(100.0), .height(100.0)], duration: 1.0) {
    print(view.frame) // print the view's frame upon completion of the animation
}

tween.onUpdate = {
    view.layoutIfNeeded() // relayout the view every time the tween is updated
}
```

### Method Chaining

Another way of assigning callbacks on a tween is to use method chaining, an extension provided to the `Tween` protocol. This allows multiple properties to be assigned in a single statement without requiring a variable to store the intermediate results.

``` swift
@discardableResult func set(onUpdate callback: @escaping Callback) -> Tween
@discardableResult func set(onStart callback: @escaping Callback) -> Tween
@discardableResult func set(onStop callback: @escaping Callback) -> Tween
@discardableResult func set(onRestart callback: @escaping Callback) -> Tween
@discardableResult func set(onPause callback: @escaping Callback) -> Tween
@discardableResult func set(onResume callback: @escaping Callback) -> Tween
@discardableResult func set(onComplete callback: @escaping Callback) -> Tween
@discardableResult func set(onKill callback: @escaping Callback) -> Tween
@discardableResult func set(onRevive callback: @escaping Callback) -> Tween
```

``` swift
let view = UIView()
view.tween(to: [.width(100.0), .height(100.0)], duration: 1.0)
    .set(onUpdate: { view.layoutIfNeeded() })
    .set(onComplete: { print(view.frame) })
```