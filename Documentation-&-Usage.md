# STween

### Creating a Tween
STween makes creating Tween animations very simple. Regardless of how it is created, a Tween requires only a few arguments:
- A target object conforming to the `STween.Tweenable` protocol
  - This protocol provides a type of object with all of the properties that can be animated, as well as a way for those animatable properties to be applied back on the target object during each update cycle.
- The properties to be animated on the target object
  - Every object conforming to the `STween.Tweenable` protocol comes with a list of properties that can be animated on the object type. This list comes via an enum called `STween.Tweenable.TweenProperty`. 
  - Each case of the enum takes an associated value, which is the value you want to be applied on the target by the end of the animation. For example, `UIView.TweenProperty.width(100.0)` means you want to animate a view's width to `100.0`. 
- The length of time for the animation

There are many other properties that can be modified on a Tween, but they are not required. See the section below, "Modifying a Tween", for more details. Here are the ways a Tween animation can be created:

1. Call the method `tween` on any object conforming to the protocol `STween.Tweenable`. Using this method creates a new Tween animation for the object it was called on. There are two overrides - one to animate a single property on the target, and one to animate an array of properties on the target.

    ``` swift
    // animate a single property on a tweenable object
    let view = UIView()
    let tween = view.tween(.width(100.0), duration: 1.0)
    ```
    ``` swift
    // animate an array of properties on a tweenable object
    let view = UIView()
    let tween = view.tween([.width(100.0), .height(100.0)], duration: 1.0)
    ```

2. Behind the scenes, the `STween.Tweenable.tween` method uses the class `STween.Tweener` to create the animation. This class stores and manages all Tween animations, and it provides two more ways of creating an animation via its `to` and `from` static methods. The only difference between these two methods is the value of the `reversed` property of the created `Tween` animation object - the state of animating *to* the target property values (`false`) or *from* the target property values (`true`).

    ``` swift
    // animate to an array of property values from the target's current property values
    let view = UIView()
    let tween = Tweener.to(target: view, properties: [.width(100.0), .height(100.0)], duration: 1.0)
    ```
    ``` swift
    // animate from an array of property values to the target's current property values
    let view = UIView()
    let tween = Tweener.from(target: view, properties: [.width(100.0), .height(100.0)], duration: 1.0)
    ```

### Modifying a Tween
...

### Controlling a Tween
...