zgt has a system of properties, which allow to easily do animations, data binding and other things.

This features revolves around the `DataWrapper(T)` struct, this struct also has a nice guarantee
as is automatically makes properties thread-safe.

The way some struct in zgt could have a property is like so:
```zig
const TestStruct = struct {
    int: DataWrapper(u32) = DataWrapper(u32).of(0)
};
```
Here we first see that to initialise a data wrapper, we use the `of(value: T)` function, simple enough.

We can also set it and get it:
```zig
var test = TestStruct {};
std.debug.print("int is {}\n", .{ test.int.get() });
test.int.set(5);
std.debug.print("int is now {}\n", .{ test.int.get() });
```
which would print
```
int is 0
int is now 5
```
We could also simply scale this to use threads as using a data wrapper is thread-safe.

## Change listeners

Now we can get to some more interesting things, it is possible to get notified every time
the value of a data wrapper changes (including when animating, at an arbitrary rate).

It can be used like so:
*TODO.*

## Animations

## Read-Modify-Write operations