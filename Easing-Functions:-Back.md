http://easings.net/#easeInBack
``` swift
/**
 The algorithmic function of a `backIn` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func backIn<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let s = Number(Defaults.overshoot)
    let n = t/d
    let z = ((s + Number(1)) * n) - s
    let m = n*n*z
    return c * m + b
}
```

***

http://easings.net/#easeOutBack
``` swift
/**
 The algorithmic function of a `backOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func backOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let one = Number(1)
    let s = Number(Defaults.overshoot)
    let n = (t/d) - one
    let z = ((s + one) * n) + s
    let m = (n*n*z) + one
    return c * m + b
}
```

***

http://easings.net/#easeInOutBack
``` swift
/**
 The algorithmic function of a `backInOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func backInOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let one = Number(1)
    let s = Number(Defaults.overshoot * 1.525)
    let x = c.half
    var n = t/(d.half)

    if n < one {
        let z = ((s + one) * n) - s
        let m = n*n*z
        return x * m + b
    } else {
        let two = Number(2)
        n -= two
        let z = ((s + one) * n) + s
        let m = (n*n*z) + two
        return x * m + b
    }
}
```