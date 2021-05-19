# Creating your first application

## Entry Point

Every `zgt` application contains a `run()` function instead of the usual `main()` function:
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
It ensures the backend has all its initialization done, for example the GTK+ backend must call `gtk_init` before being able to use any of its functions.  
Unlike other libraries, zgt should be imported with `usingnamespace` to avoid repeating `zgt.` for *every* widget. However this is not necessary and the library still works using  `const zgt = @import("zgt");`.

## Creating a window

To create a window to contain all your widgets, you can use the below code. `window.run()` runs the event loop.
```zig
var window = try Window.init();

window.resize(800, 600);
window.show();
window.run();
```
Running this will show an empty window.  
The `window.set()` is used for a GUI application to have widgets. `Button` is a simple widget that can easily be used.
This shall be put before `window.show()`:
```zig
try window.set(
    Button(.{ .label = "A Button" })
);
```

