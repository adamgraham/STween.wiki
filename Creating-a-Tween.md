STween makes creating Tween animations very simple. Regardless of how it is created, a Tween requires only a few arguments:
- A target object conforming to the `STween.Tweenable` protocol
  - This protocol provides a type of object with all of the properties that can be animated, as well as a way for those animatable properties to be applied back on the target object during each update cycle.
- The properties to be animated on the target object
  - Every object conforming to the `STween.Tweenable` protocol comes with a list of properties that can be animated on the object type. This list comes via an enum called `STween.Tweenable.TweenProperty`. 
  - Each case of the enum takes an associated value, which is the value you want to be applied on the target by the end of the animation. For example, `UIView.TweenProperty.width(100.0)` means you want to animate a view's width to `100.0`. 
- The length of time for the animation

### STween.Tweenable

The easiest way to create a Tween animation is to call the method `tween` on any object conforming to the `STween.Tweenable` protocol.

``` swift
/**
 A method to create an animation of a tweenable property on `self` with a
 given duration.

 - Parameters:
    - property: The property to be animated.
    - duration: The amount of time, in seconds, the animation will run.
    - completion: A callback invoked when the animation is finished.

 - Returns: The `Tween` control for the animation.
 */
public final func tween(_ property: Self.TweenProperty, duration: TimeInterval, completion: Callback? = nil) -> Tween {
    return Tweener.to(target: self, properties: [property], duration: duration, completion: completion)
}
```
``` swift
let view = UIView()
let tween = view.tween(.width(100.0), duration: 1.0)
```

There is also an override to the `tween` method to allow for the animation of an array of properties.

``` swift
/**
 A method to create an animation of an array of tweenable properties on
 `self` with a given duration.

 - Parameters:
    - properties: The array of properties to be animated.
    - duration: The amount of time, in seconds, the animation will run.
    - completion: A callback invoked when the animation is finished.

 - Returns: The `Tween` control for the animation.
 */
public final func tween(_ properties: [Self.TweenProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween {
    return Tweener.to(target: self, properties: properties, duration: duration, completion: completion)
}
```
``` swift
let view = UIView()
let tween = view.tween([.width(100.0), .height(100.0)], duration: 1.0)
```

### STween.Tweener

As you can see in the above implementations, the `tween` methods use the class `STween.Tweener` to create the animation. This class stores and manages all Tween animations, and it provides the more generic way of creating a Tween via its `to` static method.

``` swift
/**
 A method to instantiate a `Tween` that animates an array of properties on 
 a `Tweenable` target *to* their desired values from their current values, 
 with a given duration. The created tween will automatically be queued to
 start if `Defaults.autoStartTweens` is `true`.

 - Parameters:
    - target: The object or data structure that properties are animated on.
    - properties: The array of properties to be animated on the `target`.
    - duration: The amount of time, in seconds, the animation will run.
    - completion: A callback invoked when the animation is finished.

 - Returns: The `Tween` control for the animation.
 */
public static func to<Target: Tweenable>(target: Target, properties: [Target.TweenProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween {
    let tween = TweenAnimation(target: target, properties: properties, duration: duration)
    tween.reversed = false
    tween.callback(set: .complete, value: completion)

    add(tween)

    if Defaults.autoStartTweens {
        queue(tween)
    }

    return tween
}
```
``` swift
let view = UIView()
let tween = Tweener.to(target: view, properties: [.width(100.0), .height(100.0)], duration: 1.0)
```

Additionally, you can use the `from` static method to create an animation in reverse - the state of animating *from* the target property values instead of *to* the target property values.

``` swift
/**
 A method to instantiate a `Tween` that animates an array of properties on
 a `Tweenable` target *from* their desired values to their current values, 
 with a given duration. The created tween will automatically be queued to
 start if `Defaults.autoStartTweens` is `true`.

 - Parameters:
    - target: The object or data structure that properties are animated on.
    - properties: The array of properties to be animated on the `target`.
    - duration: The amount of time, in seconds, the animation will run.
    - completion: A callback invoked when the animation is finished.

 - Returns: The `Tween` control for the animation.
 */
public static func from<Target: Tweenable>(target: Target, properties: [Target.TweenProperty], duration: TimeInterval, completion: Callback? = nil) -> Tween {
    let tween = TweenAnimation(target: target, properties: properties, duration: duration)
    tween.reversed = true
    tween.callback(set: .complete, value: completion)

    add(tween)

    if Defaults.autoStartTweens {
        queue(tween)
    }

    return tween
}
```
``` swift
let view = UIView()
let tween = Tweener.from(target: view, properties: [.width(100.0), .height(100.0)], duration: 1.0)
```