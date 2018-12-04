STween makes creating tween animations very simple. Regardless of how it is created, a tween requires only a few arguments:
- An instance of a type conforming to the `Tweenable` protocol.
- The properties to be animated on that instance, conforming to the `TweenableProperty` protocol.
  - These are usually implemented with an enum. Each case of the enum takes an associated value, which is the value you want to be applied on the target by the end of the animation. For example, `UIViewTweenProperty.width(100.0)` means you want to animate a view's width to `100.0`. 
- The amount of time it takes the animation to complete.

### [Tweenable](https://adamgraham.github.io/STween/Protocols/Tweenable.html)

The easiest way to create a tween animation is to call the method `tween` on any object conforming to the `Tweenable` protocol. There is a method to animate a property from its current value **to** a desired value, and there is a method to animate a property **from** a desired value to its current value. Additionally, there are methods to allow for the animation of an array of properties.

``` swift
func tween<Property: TweenableProperty>(to property: Property, duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween
func tween<Property: TweenableProperty>(to properties: [Property], duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween
func tween<Property: TweenableProperty>(from property: Property, duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween
func tween<Property: TweenableProperty>(from properties: [Property], duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween
```
``` swift
let view = UIView()
view.tween(to: .width(100.0), duration: 1.0)
view.tween(to: [.width(100.0), .height(100.0)], duration: 1.0)
view.tween(from: .width(100.0), duration: 1.0)
view.tween(from: [.width(100.0), .height(100.0)], duration: 1.0)
```
Optional completion closure.
``` swift
let view = UIView()
let completion = { print(view.frame) }
view.tween(to: .width(100.0), duration: 1.0, completion: completion)
view.tween(from: .width(100.0), duration: 1.0, completion: completion)
```

### [Tweener](https://adamgraham.github.io/STween/Classes/Tweener.html)

The methods described above are merely a convenient way of creating a tween animation. Internally, those methods use the `Tweener` class to create the animation. This class stores and manages all tween animations, and it provides the more generic way of creating a tween via two methods.

``` swift
func animate<Property: TweenableProperty>(_ target: Property.Target, to properties: [Property], duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween
func animate<Property: TweenableProperty>(_ target: Property.Target, from properties: [Property], duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween
```
``` swift
let view = UIView()
Tweener.default.animate(view, to: [.width(100.0), .height(100.0)], duration: 1.0)
Tweener.default.animate(view, from: [.width(100.0), .height(100.0)], duration: 1.0)
```
Optional completion closure.
``` swift
let view = UIView()
let completion = { print(view.frame) }
Tweener.default.animate(view, to: [.width(100.0), .height(100.0)], duration: 1.0, completion: completion)
Tweener.default.animate(view, from: [.width(100.0), .height(100.0)], duration: 1.0, completion: completion)
```