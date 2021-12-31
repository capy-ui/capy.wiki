A button can be a push button.

## Instantiation function
```zig
Button(.{ .label = "Test Label" })
```
Config is a struct of the following type:
```zig
struct {
    /// The label the button will take. If this is 'Test', the user will see a button
    /// which, at the center, has the text 'Test'
    label: [:0]const u8 = "",
    /// The callback that will be called when the button is pressed
    onclick: ?fn(button: *Button_Impl) = null
};
```