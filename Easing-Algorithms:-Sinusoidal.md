``` swift
    /**
     The algorithmic function of a `sineIn` ease used to calculate a value
     between a starting and ending position at a specific point in time.

     - Parameters:
        - b: The start value (b = begin).
        - c: The change in value (c = change).
        - t: The amount of time elapsed since the start of the ease (t = time).
        - d: The total amount of time the ease will run (d = duration).

     - Returns: The value at a specific point in time from the start value.
     */
    internal static func sineIn<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
        let n = t/d
        let m = cos(n * Number.pi_half)
        return -c * m + c + b
    }
```
``` swift
    /**
     The algorithmic function of a `sineOut` ease used to calculate a value
     between a starting and ending position at a specific point in time.

     - Parameters:
        - b: The start value (b = begin).
        - c: The change in value (c = change).
        - t: The amount of time elapsed since the start of the ease (t = time).
        - d: The total amount of time the ease will run (d = duration).

     - Returns: The value at a specific point in time from the start value.
     */
    internal static func sineOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
        let n = t/d
        let m = sin(n * Number.pi_half)
        return c * m + b
    }
```
``` swift
    /**
     The algorithmic function of a `sineInOut` ease used to calculate a value
     between a starting and ending position at a specific point in time.

     - Parameters:
        - b: The start value (b = begin).
        - c: The change in value (c = change).
        - t: The amount of time elapsed since the start of the ease (t = time).
        - d: The total amount of time the ease will run (d = duration).

     - Returns: The value at a specific point in time from the start value.
     */
    internal static func sineInOut<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
        let x = c.half
        let n = t/d
        let m = cos(n * Number.pi) - Number(1)
        return -x * m + b
    }
```