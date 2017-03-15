http://easings.net/#easeInQuart
``` swift
/**
 The algorithmic function of a `quartIn` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func quartIn<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let n = t/d
    let m = n*n*n*n
    return c * m + b
}
```

***

http://easings.net/#easeOutQuart
``` swift
/**
 The algorithmic function of a `quartOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func quartOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let one = Number(1)
    let n = (t/d) - one
    let m = (n*n*n*n) - one
    return -c * m + b
}
```

***

http://easings.net/#easeInOutQuart
``` swift
/**
 The algorithmic function of a `quartInOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func quartInOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let x = c.half
    var n = t/(d.half)

    if n < Number(1) {
        let m = n*n*n*n
        return x * m + b
    } else {
        let two = Number(2)
        n -= two
        let m = (n*n*n*n) - two
        return -x * m + b
    }
}
```