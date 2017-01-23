Once a Tween has been created, there are a few properties that can be modified on it, as described in the `STween.Tween` protocol. Usually these properties should be modified before the `Tween` object is started, otherwise unexpected behaviors can result if modified while the Tween is active.

### STween.Tween

- ease

    ``` swift
    /// The `Ease` represented by `self`.
    var ease: Ease { get set }
    ```

- reversed

    ``` swift
    /// The state of `self` animating *to* the target property values (`false`) or
    /// *from* the target property values (`true`).
    ///
    /// **Note:** Has no effect once `self` is started.
    var reversed: Bool { get set }
    ```

- delay


    ``` swift
    /// The amount of time, in seconds, before `self` starts updating after
    /// starting.
    ///
    /// **Note:** Assigning has no effect once `self` is started.
    var delay: TimeInterval { get set }
    ```

- duration


    ``` swift
    /// The total amount of time, in seconds, `self` is set to run.
    ///
    /// **Note:** Assigning while `self` is active may cause undesired behavior.
    var duration: TimeInterval { get set }
    ```

### Usage