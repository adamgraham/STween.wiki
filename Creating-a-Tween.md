STween makes creating Tween animations very simple. Regardless of how it is created, a Tween requires only a few arguments:
- A target object conforming to the `STween.Tweenable` protocol
  - This protocol provides a type of object with all of the properties that can be animated, as well as a way for those animatable properties to be applied back on the target object during each update cycle.
- The properties to be animated on the target object
  - Every object conforming to the `STween.Tweenable` protocol comes with a list of properties that can be animated on the object type. This list comes via an enum called `STween.Tweenable.TweenProperty`. 
  - Each case of the enum takes an associated value, which is the value you want to be applied on the target by the end of the animation. For example, `UIViewTweenProperty.width(100.0)` means you want to animate a view's width to `100.0`. 
- The length of time for the animation

### STween.Tweenable

The easiest way to create a Tween animation is to call the method `tween` on any object conforming to the `STween.Tweenable` protocol. There is a method to animate **to** a property as well as a method to animate **from** a property. Additionally, there are overrides to the `tween` method to allow for the animation of an array of properties.

``` swift
@discardableResult func tween(to property: TweenProperty, duration: TimeInterval, completion: Callback? = nil) -> Tween
@discardableResult func tween(to properties: [TweenProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween
@discardableResult func tween(from property: TweenProperty, duration: TimeInterval, completion: Callback? = nil) -> Tween
@discardableResult func tween(from properties: [TweenProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween
```
``` swift
let view = UIView()
view.tween(to: .width(100.0), duration: 1.0)
view.tween(to: [.width(100.0), .height(100.0)], duration: 1.0)
view.tween(from: .width(100.0), duration: 1.0)
view.tween(from: [.width(100.0), .height(100.0)], duration: 1.0)
```

### STween.Tweener

The `tween` methods described above are merely a convenience way of creating an animation, but internally they use the class `STween.Tweener` to create the animation. This class stores and manages all Tween animations, and it provides the more generic way of creating a Tween via two static methods.

``` swift
@discardableResult public static func animate<Target: Tweenable>(_ target: Target, to properties: [Target.TweenProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween
@discardableResult public static func animate<Target: Tweenable>(_ target: Target, from properties: [Target.TweenProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween
```
``` swift
let view = UIView()
Tweener.animate(view, to: [.width(100.0), .height(100.0)], duration: 1.0)
Tweener.animate(view, from: [.width(100.0), .height(100.0)], duration: 1.0)
```

### Completion Events (Optional)

Every method of creating a tween allows for an optional completion closure that will be invoked when the animation is finished. Note: the examples below use Swift's trailing closure syntax.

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