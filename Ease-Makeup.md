An `Ease` is a data type comprised of two properties, an algorithmic classification and an acceleration pattern, which together describe a function that calculates position over time, providing the sense of motion.

> Nothing in nature moves linearly from one point to another. In reality, things tend to accelerate or decelerate as they move. Our brains are wired to expect this kind of motion, so when animating you should use this to your advantage. Natural motion makes your users feel more comfortable with your apps, which in turn leads to a better overall experience. \- [Paul Lewis](https://developers.google.com/web/fundamentals/design-and-ux/animations/the-basics-of-easing)

### [Ease](https://adamgraham.github.io/STween/Structs/Ease.html)

``` swift
struct Ease {

    /// The algorithmic classification of the ease.
    let classification: EaseClassification
    /// The acceleration pattern of the ease.
    let curve: EaseCurve

}
```

These two properties are mapped to an `EaseFunction` that is used when animating and interpolating values. More information on easing functions [here](https://github.com/adamgraham/STween/wiki/Easing-Functions). See below for the different types of algorithmic classifications and acceleration curves, and visit [easings.net](https://easings.net/) for a visualization of each type of ease.

### [EaseClassification](https://adamgraham.github.io/STween/Enums/EaseClassification.html)

``` swift
enum EaseClassification {

    /// A "linear" algorithmic classification – a 1st degree polynomial.
    ///
    /// This is also considered "none" or "no ease".
    case linear

    /// A "sinusoidal" algorithmic classification.
    case sine

    /// A "cubic" algorithmic classification – a 3rd degree polynomial.
    case cubic

    /// A "quadratic" algorithmic classification – a 2nd degree polynomial.
    case quad

    /// A "quartic" algorithmic classification – a 4th degree polynomial.
    case quart

    /// A "quintic" algorithmic classification – a 5th degree polynomial.
    case quint

    /// An "exponential" algorithmic classification.
    case expo

    /// A "circular" algorithmic classification.
    case circ

    /// A "back" algorithmic classification.
    case back

    /// An "elastic" algorithmic classification.
    case elastic

    /// A "bounce" algorithmic classification.
    case bounce

}
```

### [EaseCurve](https://adamgraham.github.io/STween/Enums/EaseCurve.html)

``` swift
/// The acceleration pattern of an ease.
enum EaseCurve {

    /// No acceleration pattern, i.e., linear.
    case none

    /// An acceleration pattern that is more condensed in the beginning and expands as it
    /// continues. This mimics the motion of starting slow then speeding up.
    case `in`

    /// An acceleration pattern that is more expanded in the beginning and condenses as it
    /// continues. This mimics the motion of starting fast then slowing down.
    case out

    /// An acceleration pattern that is more condensed in the beginning, expands as it
    /// continues, then condenses again near the end. This mimics the motion of starting slow,
    /// speeding up, then slowing down.
    case inOut

}
```