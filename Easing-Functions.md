Easing functions calculate the number between a start and end value at a specific point in time.
In simpler terms, an easing function determines the path/motion used to get from point **A** to point **B**.

> "The aspect of time is crucial to motion — things change over time.
> Nothing can move in “zero time”, or be in two places at once. In other
> words, a position needs time to change, and it can have only one value
> at a specific point in time.
>
> Because position and time have this one-to-one relationship, we can say
> that position is a function of time. This means that, given a specific point
> in time, we can find one, and only one, corresponding position."
> \- [Robert Penner](http://robertpenner.com/easing/penner_chapter7_tweening.pdf)

### [EaseFunction](https://adamgraham.github.io/STween/Enums/EaseFunction.html)

Easing functions are declared according to definition shown below. Any floating-point value conforming to the `InterpolatableNumber` protocol can be used with the easing functions (Double, CGFloat`, etc). This acts as a type constraint on every easing function in order to eliminate type casts and improve performance.
``` swift
enum EaseFunction<Number: InterpolatableNumber> {

    /**
     Calculates the number between a start and end value at a specific point in time.

     - Parameters:
         - b: The start value (b = begin).
         - c: The change in value (c = change).
         - t: The elapsed time of the ease (t = time).
         - d: The duration of the ease (d = duration).

     - Returns: The number between the start and end value at a specific point in time.
     */
    typealias Definition = (
        _ b: Number,
        _ c: Number,
        _ t: Number,
        _ d: Number) -> Number

}
```

### Breaking it down

The simplest easing function is that of linear interpolation, but most easing functions follow the same structure with different levels of added complexity.

``` swift
return (c * t/d) + b
```

- `c` is the change in value (end value - start value)
- `t/d` is a percentage of time – how far along is the interpolation (elapsed / duration)
- `b` is the start value

Another way of looking at this is through the linear equation. You can see that it follows an identical structure.

```
y = mx + b
```

- `m` is the slope, the change in value (end value - start value)
- `x` is the variable, the percentage of time (elapsed / duration)
- `b` is the y-intercept, the offset, the start value

### Visual References

- Sinusoidal: [In](https://easings.net/#easeInSine), [Out](https://easings.net/#easeOutSine), [InOut](https://easings.net/#easeInOutSine)
- Cubic: [In](https://easings.net/#easeInCubic), [Out](https://easings.net/#easeOutCubic), [InOut](https://easings.net/#easeInOutCubic)
- Quadratic: [In](https://easings.net/#easeInQuad), [Out](https://easings.net/#easeOutQuad), [InOut](https://easings.net/#easeInOutQuad)
- Quartic: [In](https://easings.net/#easeInQuart), [Out](https://easings.net/#easeOutQuart), [InOut](https://easings.net/#easeInOutQuart)
- Quintic: [In](https://easings.net/#easeInQuint), [Out](https://easings.net/#easeOutQuint), [InOut](https://easings.net/#easeInOutQuint)
- Exponential: [In](https://easings.net/#easeInExpo), [Out](https://easings.net/#easeOutExpo), [InOut](https://easings.net/#easeInOutExpo)
- Circular: [In](https://easings.net/#easeInCirc), [Out](https://easings.net/#easeOutCirc), [InOut](https://easings.net/#easeInOutCirc)
- Back: [In](https://easings.net/#easeInBack), [Out](https://easings.net/#easeOutBack), [InOut](https://easings.net/#easeInOutBack)
- Elastic: [In](https://easings.net/#easeInElastic), [Out](https://easings.net/#easeOutElastic), [InOut](https://easings.net/#easeInOutElastic)
- Bounce: [In](https://easings.net/#easeInBounce), [Out](https://easings.net/#easeOutBounce), [InOut](https://easings.net/#easeInOutBounce)