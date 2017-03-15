http://easings.net/#easeInBounce
``` swift
/**
 The algorithmic function of a `bounceIn` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func bounceIn<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let m = EaseAlgorithms.bounceOut(b: Number(0), c: c, t: d-t, d: d)
    return c - m + b
}
```

***

http://easings.net/#easeOutBounce
``` swift
/**
 The algorithmic function of a `bounceOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func bounceOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    var n = t/d
    let z: Number

    if n < Number(1.000 / 2.750) {
        z = Number(0)
    } else if n < Number(2.000 / 2.750) {
        n -= Number(1.500 / 2.750)
        z = Number(0.75)
    } else if n < Number(2.500 / 2.750) {
        n -= Number(2.250 / 2.750)
        z = Number(0.9375)
    } else {
        n -= Number(2.625 / 2.750)
        z = Number(0.984375)
    }

    let m = (Number(7.5625) * (n*n)) + z
    return c * m + b
}
```

***

http://easings.net/#easeInOutBounce
``` swift
/**
 The algorithmic function of a `bounceInOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func bounceInOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    if t < (d.half) {
        let z = t.double
        let m = EaseAlgorithms.bounceIn(b: Number(0), c: c, t: z, d: d).half
        return m + b
    } else {
        let x = c.half
        let z = (t.double)-d
        let m = (EaseAlgorithms.bounceOut(b: Number(0), c: c, t: z, d: d).half) + x
        return m + b
    }
}
```