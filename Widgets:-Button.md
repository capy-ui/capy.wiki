A button can be a push button.

## Instantiation function
```zig
Button(.{ .label = "Test Label" })
```
Config is a struct of the following type:
```zig
struct {
    /// The label the button will take. For example, if this is 'Test',
    /// the user will see a button which, at the center, has the text 'Test'
    label: [:0]const u8 = "",
    /// The callback that will be called when the button is pressed
    onclick: ?fn(button: *Button_Impl) = null
};
```

## Example
```zig
fn onButtonClicked(button: *zgt.Button_Impl) !void {
    button.setLabel("Stop!");
}

try window.set(
    zgt.Button(.{ .label = "Click Me", .onclick = onButtonClicked })
);
```

## Functions
Name | Description
---- | -----------
`fn getLabel() [:0]const u8` | Gets the label
`fn setLabel(label: [:0]const u8) void` | Sets the label

*Note: `label` hasn't been migrated to a DataWrapper yet and thus isn't a property.*

## Properties
Name | Description
---- | -----------
`enabled` | Whether the button can be pressed or not, defaults to `true`. *This is not yet implemented in backend.*