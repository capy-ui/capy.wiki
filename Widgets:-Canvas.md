Arbitrary size area on which the application may draw any content.

It also has the particularity of being the only component on which the
draw handler works.

## Instantiation function
Example:
```zig
Canvas(.{})
    .addDrawHandler(drawCanvas);
```
Config is a struct of the following type:
```zig
struct {};
```

## Functions
None

## Properties
Name | Description
---- | -----------
`preferredSize` | Optional `Size` giving the preferred size of the canvas

*Note: `preferredSize` has not yet been migrated to use DataWrapper*