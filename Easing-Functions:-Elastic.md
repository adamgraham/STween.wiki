http://easings.net/#easeInElastic
``` swift
/**
 The algorithmic function of an `elasticIn` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func elasticIn<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let one = Number(1)
    var n = t/d

    if t == Number(0) {
        return b
    } else if n == one {
        return b + c
    }

    let p = d * Number(0.3) // period
    let a = c // amplitude
    let s = p * Number(0.25)
    n -= one

    let m1_z = Number(10) * n
    let m1 = a * pow(Number(2), m1_z)

    let m2_z = (n*d) - s
    let m2 = sin(m2_z * Number.pi_double / p)

    let m = -(m1 * m2)
    return m + b
}
```

***

http://easings.net/#easeOutElastic
``` swift
/**
 The algorithmic function of an `elasticOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func elasticOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let n = t/d

    if t == Number(0) {
        return b
    } else if n == Number(1) {
        return b + c
    }

    let p = d * Number(0.3) // period
    let a = c // amplitude
    let s = p * Number(0.25)

    let m1_z = -Number(10) * n
    let m1 = a * pow(Number(2), m1_z)

    let m2_z = (n*d) - s
    let m2 = sin(m2_z * Number.pi_double / p)

    let m = m1 * m2
    return c + m + b
}
```

***

http://easings.net/#easeInOutElastic
``` swift
/**
 The algorithmic function of an `elasticInOut` ease used to calculate a value
 between a starting and ending position at a specific point in time.

 - Parameters:
    - b: The start value (b = begin).
    - c: The change in value (c = change).
    - t: The amount of time elapsed since the start of the ease (t = time).
    - d: The total amount of time the ease will run (d = duration).

 - Returns: The value at a specific point in time from the start value.
 */
internal static func elasticInOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
    let two = Number(2)
    var n = t/(d.half)

    if t == Number(0) {
        return b
    } else if n == two {
        return b + c
    }

    let one = Number(1)
    let p = d * Number(0.45) // period
    let a = c // amplitude
    let s = p * Number(0.25)

    if n < one {
        n -= one

        let m1_z = Number(10) * n
        let m1 = a * pow(Number(2), m1_z)

        let m2_z = (n*d) - s
        let m2 = sin(m2_z * Number.pi_double / p)

        let m = -(m1 * m2).half
        return m + b
    } else {
        n -= one

        let m1_z = -Number(10) * n
        let m1 = a * pow(Number(2), m1_z)

        let m2_z = (n*d) - s
        let m2 = sin(m2_z * Number.pi_double / p)

        let m = (m1 * m2).half
        return c + m + b
    }
}
```