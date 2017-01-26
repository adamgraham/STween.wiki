http://easings.net/#easeInExpo
``` swift
/**
 The algorithmic function of an `expoIn` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func expoIn<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    if t == Number(0) {
        return b
    } else {
        let n = t/d
        let z = Number(10) * (n - Number(1))
        let m = pow(Number(2), z)
        return c * m + b
    }
}
```

***

http://easings.net/#easeOutExpo
``` swift
/**
 The algorithmic function of an `expoOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func expoOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    if t == d {
        return b + c
    } else {
        let n = t/d
        let z = -Number(10) * n
        let m = -pow(Number(2), z) + Number(1)
        return c * m + b
    }
}
```

***

http://easings.net/#easeInOutExpo
``` swift
/**
 The algorithmic function of an `expoInOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func expoInOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    if t == Number(0) {
        return b
    } else if t == d {
        return b + c
    }

    let one = Number(1)
    let x = c.half
    var n = t/(d.half)

    if n < one {
        let z = Number(10) * (n - one)
        let m = pow(Number(2), z)
        return x * m + b
    } else {
        n -= one
        let two = Number(2)
        let z = -Number(10) * n
        let m = -pow(two, z) + two
        return x * m + b
    }
}
```