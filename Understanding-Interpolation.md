In order to animate data values, a type must conform to the `STween.Interpolatable` protocol. This protocol provides the necessary interpolation functionality to calculate the value between a starting and ending position at a specific point in time. Interpolating a new value every update cycle over a period of time creates a smooth animation of the data. The unique thing about this protocol is that it can be applied to any data type comprised of numbers, thus allowing for the animation of many types of objects.

### STween.Interpolatable

The `interpolate` method of the `STween.Interpolatable` protocol works as a bridge between the animating object and the easing algorithms defined in the `STween.EasingAlgorithms` class. For each property on the data type that needs to be interpolated, the starting and ending value is passed to the easing algorithm along with a duration and elapsed time. The elapsed time divided over the duration acts a percentage, which is then used to calculate the value between the starting and ending position. Pass all of this information through a specific easing algorithm and the result is an interpolated value. Transform these interpolated values into the desired data type and then it can be applied back on the animating object.

``` swift
/// A protocol to provide interpolation functionality.
public protocol Interpolatable {

    associatedtype InterpolationType

    /**
     A class method to calculate the value between a starting and ending position at a
     specific point in time.

     - Parameters:
        - ease: The `Ease` used to interpolate values.
        - startValue: The start value passed to the `ease` algorithm.
        - endValue: The end value passed to the `ease` algorithm.
        - elapsed: The elapsed amount of time passed to the `ease` algorithm.
        - duration: The duration of time passed to the `ease` algorithm.

     - Returns: The value interpolated between the start and end value.
     */
    static func interpolate(with ease: Ease,
                            startValue: InterpolationType, endValue: InterpolationType,
                            elapsed: TimeInterval, duration: TimeInterval) -> InterpolationType

}
```

### Examples

``` swift
extension Interpolatable where Self: UnsignedInteger {

    public static func interpolate(with ease: Ease,
                                   startValue: Self, endValue: Self,
                                   elapsed: TimeInterval, duration: TimeInterval) -> Self {

        let start = Double(unsignedInteger: startValue)
        let end = Double(unsignedInteger: endValue)
        let value = ease.interpolate(startValue: start, endValue: end,
                                     elapsed: elapsed, duration: duration)

        return Self(UIntMax(value))
    }
    
}
```
``` swift
extension CGPoint: Interpolatable {

    public static func interpolate(with ease: Ease,
                                   startValue: CGPoint, endValue: CGPoint,
                                   elapsed: TimeInterval, duration: TimeInterval) -> CGPoint {

        let interpolate: (CGFloat, CGFloat) -> CGFloat = { (start, end) in
            return ease.interpolate(startValue: start, endValue: end, elapsed: CGFloat(elapsed), duration: CGFloat(duration))
        }

        let x = interpolate(startValue.x, endValue.x)
        let y = interpolate(startValue.y, endValue.y)

        return CGPoint(x: x, y: y)
    }

}
```
``` swift
extension CIColor: Interpolatable {

    public static func interpolate(with ease: Ease,
                                   startValue: CIColor, endValue: CIColor,
                                   elapsed: TimeInterval, duration: TimeInterval) -> CIColor {

        let interpolate: (CGFloat, CGFloat) -> CGFloat = { (start, end) in
            return ease.interpolate(startValue: start, endValue: end, elapsed: CGFloat(elapsed), duration: CGFloat(duration))
        }

        let red = interpolate(startValue.red, endValue.red)
        let green = interpolate(startValue.green, endValue.green)
        let blue = interpolate(startValue.blue, endValue.blue)
        let alpha = interpolate(startValue.alpha, endValue.alpha)

        return CIColor(red: red, green: green, blue: blue, alpha: alpha)
    }

}
```
``` swift
extension Date: Interpolatable {

    public static func interpolate(with ease: Ease,
                                   startValue: Date, endValue: Date,
                                   elapsed: TimeInterval, duration: TimeInterval) -> Date {

        let timeInterval = ease.interpolate(startValue: startValue.timeIntervalSince1970, endValue: endValue.timeIntervalSince1970, elapsed: elapsed, duration: duration)
        return Date(timeIntervalSince1970: timeInterval)
    }
    
}
```