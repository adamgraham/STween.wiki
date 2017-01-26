``` swift
    /**
     The algorithmic function of a `linear` ease used to calculate a value
     between a starting and ending position at a specific point in time.
     
     - Parameters:
        - b: The start value (b = begin).
        - c: The change in value (c = change).
        - t: The amount of time elapsed since the start of the ease (t = time).
        - d: The total amount of time the ease will run (d = duration).
     
     - Returns: The value at a specific point in time from the start value.
     */
    internal static func linear<Number: FloatingPoint>(b: Number, c: Number, t: Number, d: Number) -> Number {
        let n = t/d
        return c * n + b
    }
```