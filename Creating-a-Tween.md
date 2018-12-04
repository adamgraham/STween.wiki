STween makes creating Tween animations very simple. Regardless of how it is created, a Tween requires only a few arguments:
- An instance of a type conforming to the `Tweenable` protocol.
- The properties to be animated on the instance, conforming to the `TweenableProperty` protocol.
  - These are usually implemented with an enum. Each case of the enum takes an associated value, which is the value you want to be applied on the target by the end of the animation. For example, `UIViewTweenProperty.width(100.0)` means you want to animate a view's width to `100.0`. 
- The amount of time it takes the animation to complete.

### Tweenable

The easiest way to create a Tween animation is to call the method `tween` on any object conforming to the `Tweenable` protocol. There is a method to animate **to** a property as well as a method to animate **from** a property. Additionally, there are methods to allow for the animation of an array of properties.

``` swift
func tween<Property: TweenableProperty>(to property: Property, duration: TimeInterval, completion: Callback? = nil) -> Tween
func tween<Property: TweenableProperty>(to properties: [Property], duration: TimeInterval, completion: Callback? = nil) -> Tween
func tween<Property: TweenableProperty>(from property: Property, duration: TimeInterval, completion: Callback? = nil) -> Tween
func tween<Property: TweenableProperty>(from properties: [Property], duration: TimeInterval, completion: Callback? = nil) -> Tween
```
``` swift
let view = UIView()
view.tween(to: .width(100.0), duration: 1.0)
view.tween(to: [.width(100.0), .height(100.0)], duration: 1.0)
view.tween(from: .width(100.0), duration: 1.0)
view.tween(from: [.width(100.0), .height(100.0)], duration: 1.0)
```

### Tweener

The methods described above are merely a convenient way of creating an animation. Internally, they use the class `Tweener` to create the animation. This class stores and manages all Tween animations, and it provides the more generic way of creating a Tween via two static methods.

``` swift
static func animate<Property: TweenableProperty>(_ target: Property.Target, to properties: [Property], duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween
static func animate<Property: TweenableProperty>(_ target: Property.Target, from properties: [Property], duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween
```
``` swift
let view = UIView()
Tweener.animate(view, to: [.width(100.0), .height(100.0)], duration: 1.0)
Tweener.animate(view, from: [.width(100.0), .height(100.0)], duration: 1.0)
```

### Completion Events (Optional)

Every method of creating a tween allows for an optional completion closure that will be invoked when the animation is finished.

``` swift
let view = UIView()

view.tween(to: .width(100.0), duration: 1.0) {
    // handle completion event
    view.layoutIfNeeded()
}

Tweener.animate(view, from: [.height(100.0)], duration: 1.0) {
    // handle completion event
    view.layoutIfNeeded()
}
```
_Note: The above examples use Swift's trailing closure syntax._