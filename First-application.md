# Creating your first application

## Entry Point

A basic `zgt` application contains a `run()` function instead of the usual `main()` function. Thus we can start with this code:
```zig
usingnamespace @import("zgt");

pub fn run() !void {
    
}
```

The above code is equivalent to:
```zig
usingnamespace @import("zgt");

pub fn main() !void {
    try zgtBackend.init();
}
```
Using `run()` or `zgtBackend.init()` initializes the backend. For example the GTK+ backend must call `gtk_init` before using any of its functions.
Unlike other libraries, zgt can be be imported with `usingnamespace` to avoid repeating `zgt.` for *every* widget. However this is not necessary and the library still works using  `const zgt = @import("zgt");`.

## Creating a window

To create a window that will contain widgets we will add, you must
1. Create a window using `Window.init()`
2. (Optionally) Resize the window using `window.resize(u32, u32)`
3. Show the window with `window.show()`
4. Start the event loop with `window.run()`

This can be written in code as
```zig
var window = try Window.init();

window.resize(800, 600);
window.show();
window.run();
```
Running this will show an empty window.  
The `window.set()` is used to set the primary widget (a button, a label, ... or more usually a container) to your window.  
We will use the `Button` widget to see how to initialize a widget.

First, in `zgt` you create a widget using a function and not using struct initialisation. So it would look like `Button( something here )`.
Widgets are configured using a single struct that is always placed first. For now, we will only use the `label` field from `Button`'s configuration struct.

Using Zig's anonymous struct literal, we can easily have a labelled button `Button(.{ .label = "A Button" })`. Then we just need to put that button as argument to the `try window.set(anywidget)` function. Note that in the documentation, `anywidget`, which is implemented using `anytype`, refers to any widget constructed with their function or the [Widget](https://github.com/zenith391/zgt/wiki/Widget) type.

In sum, the below code that must be before `window.show()` and `window.run()` does what was explained above:
```zig
try window.set(
    Button(.{ .label = "A Button" })
);
```

