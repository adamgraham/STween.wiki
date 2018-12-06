STween makes creating tween animations very simple. Regardless of how it is created, a tween requires only a few arguments:
- An instance of a type conforming to the `Tweenable` protocol.
- The properties to be animated on that instance, conforming to the `TweenableProperty` protocol. 
- The amount of time it takes the animation to complete.

### [TweenableProperty](https://adamgraham.github.io/STween/Protocols/TweenableProperty.html)

Before a type can be animated with a tween, any properties on that type that are to be animatable need to conform to the `TweenableProperty` protocol. When conforming to this protocol, an associated type is used to link the properties to a given type.

These are usually implemented with an enum. Each case of the enum takes an associated value, which is the value you want to be applied on the target by the end of the animation.

``` swift
enum UIViewTweenProperty: TweenableProperty {

    case width(CGFloat)
    case height(CGFloat)

    func value(from object: UIView) -> UIViewTweenProperty {
        switch self {
        case .width:
            return .width(object.frame.width)
        case .height:
            return .height(object.frame.height)
        }
    }

    func apply(to object: UIView) {
        switch self {
        case let .width(value):
            object.frame.size.width = value
        case let .height(value):
            object.frame.size.height = value
        }
    }

}
```

Using this example, a tween with the animatable properties of `UIViewTweenProperty.width(100.0)` and `UIViewTweenProperty.height(100.0)` means the animation is going to tween a `UIView`'s width and height to `100.0`.

### [Tweenable](https://adamgraham.github.io/STween/Protocols/Tweenable.html)

The easiest way to create a tween animation is to call the method `tween` on any object conforming to the `Tweenable` protocol. Conforming to the protocol doesn't require any implementation other than defining the properties that are animatable using the `TweenableProperty` protocol described above.

There is a method to animate a property from its current value **to** a desired value, and there is a method to animate a property **from** a desired value to its current value. Additionally, there are methods to allow for the animation of an array of properties.

``` swift
func tween<Property: TweenableProperty>(to property: Property, duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween where Property.Target == Self
func tween<Property: TweenableProperty>(to properties: [Property], duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween where Property.Target == Self
func tween<Property: TweenableProperty>(from property: Property, duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween where Property.Target == Self
func tween<Property: TweenableProperty>(from properties: [Property], duration: TimeInterval, completion: Tween.Callback? = nil) -> Tween where Property.Target == Self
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