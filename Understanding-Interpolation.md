In order to animate data values, a type must conform to the `Interpolatable` protocol. This protocol provides the necessary interpolation functionality to calculate the value between a start and end value at a specific point in time. Interpolating a new value every update cycle over a period of time creates a smooth animation of the data. The unique thing about this protocol is that it can be applied to any data type comprised of numbers, thus allowing for the animation of many types of objects.

### [Interpolatable](https://adamgraham.github.io/STween/Protocols/Interpolatable.html)

The `interpolate` method of the `Interpolatable` protocol works as a bridge between the animating object and the functions defined in the `EasingFunction` enum (see [this page](https://github.com/adamgraham/STween/wiki/Easing-Functions) for more information). For each property on the data type that needs to be interpolated, the start and end value is passed to the easing function along with a duration and elapsed time. The elapsed time divided over the duration acts a percentage, which is then used to get the resulting interpolated value between the start and end value. Transform these interpolated values into the desired data type, then it can be applied back to the object being animated.

``` swift
/**
 Calculates the value between a start and end value at a specific point in time.

 - Parameters:
    - ease: The `Ease` used to interpolate values.
    - start: The start value passed to the `ease` function.
    - end: The end value passed to the `ease` function.
    - elapsed: The elapsed amount of time passed to the `ease` function.
    - duration: The duration of time passed to the `ease` function.

 - Returns: The value interpolated between the start and end value.
 */
static func interpolate(from start: Self, to end: Self, with ease: Ease,
                        elapsed: TimeInterval, duration: TimeInterval) -> Self
```

### Examples

``` swift
extension Interpolatable where Self: SignedInteger {

    static func interpolate(from start: Self, to end: Self, with ease: Ease,
                            elapsed: TimeInterval, duration: TimeInterval) -> Self

        let value = ease.interpolate(from: Double(start), to: Double(end), 
                                     elapsed: elapsed, duration: duration)

        return Self(value)
    }
    
}
```
``` swift
extension CGPoint: Interpolatable {

    static func interpolate(from start: CGPoint, to end: CGPoint, with ease: Ease,
                            elapsed: TimeInterval, duration: TimeInterval) -> CGPoint

        let interpolate: (CGFloat, CGFloat) -> CGFloat = { (start, end) in
            return ease.interpolate(from: start, to: end, elapsed: CGFloat(elapsed), duration: CGFloat(duration))
        }

        let x = interpolate(start.x, end.x)
        let y = interpolate(start.y, end.y)

        return CGPoint(x: x, y: y)
    }

}
```
``` swift
extension UIColor: Interpolatable {

    static func interpolate(from start: UIColor, to end: UIColor, with ease: Ease,
                            elapsed: TimeInterval, duration: TimeInterval) -> UIColor {

        let interpolate: (CGFloat, CGFloat) -> CGFloat = { (start, end) in
            return ease.interpolate(from: start, to: end, elapsed: CGFloat(elapsed), duration: CGFloat(duration))
        }

        let startComponents = start.components
        let endComponents = end.components

        let red = interpolate(startComponents.red, endComponents.red)
        let green = interpolate(startComponents.green, endComponents.green)
        let blue = interpolate(startComponents.blue, endComponents.blue)
        let alpha = interpolate(startComponents.alpha, endComponents.alpha)

        return UIColor(red: red, green: green, blue: blue, alpha: alpha)
    }
    
}
```
``` swift
extension Date: Interpolatable {

    static func interpolate(from start: Date, to end: Date, with ease: Ease,
                            elapsed: TimeInterval, duration: TimeInterval) -> Date

        let timeInterval = ease.interpolate(from: startValue.timeIntervalSince1970, 
                                            to: endValue.timeIntervalSince1970, 
                                            elapsed: elapsed, duration: duration)

        return Date(timeIntervalSince1970: timeInterval)
    }
    
}
```