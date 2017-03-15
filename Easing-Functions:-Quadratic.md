http://easings.net/#easeInQuad
``` swift
/**
 The algorithmic function of a `quadIn` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func quadIn<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let n = t/d
    let m = n*n
    return c * m + b
}
```

***

http://easings.net/#easeOutQuad
``` swift
/**
 The algorithmic function of a `quadOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func quadOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let n = t/d
    let m = n*(n - Number(2))
    return -c * m + b
}
```

***

http://easings.net/#easeInOutQuad
``` swift
/**
 The algorithmic function of a `quadInOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func quadInOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let one = Number(1)
    let x = c.half
    var n = t/(d.half)

    if n < one {
        let m = n*n
        return x * m + b
    } else {
        n -= one
        let m = n*(n - Number(2)) - one
        return -x * m + b
    }
}
```