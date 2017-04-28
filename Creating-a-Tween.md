STween makes creating Tween animations very simple. Regardless of how it is created, a Tween requires only a few arguments:
- A target object conforming to the `STween.Tweenable` protocol
- The properties to be animated on the target object, conforming to the `STween.TweenableProperty` protocol
  - These are usually implemented with an enum. Each case of the enum takes an associated value, which is the value you want to be applied on the target by the end of the animation. For example, `UIViewTweenProperty.width(100.0)` means you want to animate a view's width to `100.0`. 
- The length of time for the animation

### STween.Tweenable

The easiest way to create a Tween animation is to call the method `tween` on any object conforming to the `STween.Tweenable` protocol. There is a method to animate **to** a property as well as a method to animate **from** a property. Additionally, there are overrides to the `tween` method to allow for the animation of an array of properties.

``` swift
func tween<TweenProperty: TweenableProperty>(to property: TweenProperty, duration: TimeInterval, completion: Callback? = nil) -> Tween
func tween<TweenProperty: TweenableProperty>(to properties: [TweenProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween
func tween<TweenProperty: TweenableProperty>(from property: TweenProperty, duration: TimeInterval, completion: Callback? = nil) -> Tween
func tween<TweenProperty: TweenableProperty>(from properties: [TweenProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween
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
static func animate<TargetProperty: TweenableProperty>(_ target: TargetProperty.TweenableType, to properties: [TargetProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween
static func animate<TargetProperty: TweenableProperty>(_ target: TargetProperty.TweenableType, from properties: [TargetProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween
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