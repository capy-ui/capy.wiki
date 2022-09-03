# Installation

This section will help you installing and being ready to use `capy` on your computer, which is necessary before using it.

**If you're starting a new project,
simply clone [capy-template](https://github.com/zenith391/capy-template)
and follow build instructions**

Otherwise if you're adding capy to an already existing project:  

Before proceeding, you must first install the [zigmod](https://github.com/nektro/zigmod) package manager.
Then, in the folder of your project,
you can execute the following commands:
```sh
zigmod init
```
In your `build.zig`, add:
```diff
diff --git a/usr/bin/ziglang/lib/zig/init-exe/build.zig b/build.zig
index 29b50b5..ccbb74b 100644
--- a/usr/bin/ziglang/lib/zig/init-exe/build.zig
+++ b/build.zig
@@ -1,6 +1,7 @@
 const std = @import("std");
+const deps = @import("deps.zig");

-pub fn build(b: *std.build.Builder) void {
+pub fn build(b: *std.build.Builder) !void {
     // Standard target options allows the person running `zig build` to choose
     // what target to build for. Here we do not override the defaults, which
     // means any target is allowed, and the default is native. Other options
@@ -11,7 +12,9 @@ pub fn build(b: *std.build.Builder) void {
     // between Debug, ReleaseSafe, ReleaseFast, and ReleaseSmall.
     const mode = b.standardReleaseOptions();

-    const exe = b.addExecutable("$", "src/main.zig");
+    const exe = b.addExecutable("capy-template", "src/main.zig");
+    const pathToCapy = ".zigmod/deps/git/github.com/zenith391/capy/";
     exe.setTarget(target);
     exe.setBuildMode(mode);
+    try deps.imports.capy.install(exe, pathToCapy);
     exe.install();
```
And in your `zigmod.yml` file, add:
```diff
diff --git a/default_zigmod.yml b/zigmod.yml
index e39f6f1..4774adb 100644
--- a/default_zigmod.yml
+++ b/zigmod.yml
@@ -2,4 +2,6 @@ id: Random ID
 name: Your app name
 license: Your license
 description: A description.
+build_dependencies:
+    - src: git https://github.com/zenith391/capy
 root_depedencies:
```
Ensure that [zigmod](https://github.com/nektro/zigmod) package manager is installed.
Then you can execute the following commands:
```sh
zigmod fetch
```
