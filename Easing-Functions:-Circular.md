http://easings.net/#easeInCirc
``` swift
/**
 The algorithmic function of a `circIn` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func circIn<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let one = Number(1)
    let n = t/d
    let z = one - (n*n)
    let m = sqrt(z) - one
    return -c * m + b
}
```

***

http://easings.net/#easeOutCirc
``` swift
/**
 The algorithmic function of a `circOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func circOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let one = Number(1)
    let n = (t/d) - one
    let z = one - (n*n)
    let m = sqrt(z)
    return c * m + b
}
```

***

http://easings.net/#easeInOutCirc
``` swift
/**
 The algorithmic function of a `circInOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func circInOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let one = Number(1)
    let x = c.half
    var n = t/(d.half)

    if n < one {
        let z = one - (n*n)
        let m = sqrt(z) - one
        return -x * m + b
    } else {
        n -= Number(2)
        let z = one - (n*n)
        let m = sqrt(z) + one
        return x * m + b
    }
}
```