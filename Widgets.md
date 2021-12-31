## What are widgets?

Widgets in zgt are represented in two ways due to lack of OOP:
- The actual widget (Button, TextArea...) , which we will now call the **component** and which is first stored in the stack (with your window.set call) and then stored in heap when properly initialised.
- The generic widget, which we will now call the **widget**, is represented by the `zgt.Widget` struct which contains a pointer to the component's class and data and some other properties.

## Functions

To check if a widget is backing a given component, the following code can be used:
```zig
if (widget.is(Button_Impl)) { // is the widget representing a button?
    // ...
}
```

Similarly, if you're sure a widget represents a button, you can do
```zig
const button: *Button_Impl = widget.as(Button_Impl);
```

And finally,
```zig
if (widget.is(Button_Impl)) {
    const button = widget.as(Button_Impl);
    // ...
}
```
can be shortened to
```zig
if (widget.cast(Button_Impl)) |button| {
    // ...
}
```