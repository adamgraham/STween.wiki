Easing algorithms calculate the value between a starting and ending position at a specific point in time. In simpler terms, these algorithms determine what path is used to get from point "A" to point "B".

> "The aspect of time is crucial to motion — things change over time.
> Nothing can move in “zero time”, or be in two places at once. In other
> words, a position needs time to change, and it can have only one value
> at a specific point in time.
>
> Because position and time have this one-to-one relationship, we can say
> that position is a function of time. This means that, given a specific point
> in time, we can find one, and only one, corresponding position."
> \- [Robert Penner](http://robertpenner.com/easing/penner_chapter7_tweening.pdf)

``` swift
/**
 A method to calculate a value between a starting and ending position at 
 a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal typealias EaseAlgorithm<Number: FloatingPoint> = (
    _ b: Number,
    _ c: Number,
    _ t: Number,
    _ d: Number) -> Number
```

- [Linear]()
- [Sinusoidal]()
- [Cubic]()
- [Quadratic]()
- [Quartic]()
- [Quintic]()
- [Exponential]()
- [Circular]()
- [Back]()
- [Elastic]()
- [Bounce]()