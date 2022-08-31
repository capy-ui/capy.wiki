# Installation

This section will help you installing and being ready to use `capy` on your computer, which is necessary before using it.

Create a new folder which will contain your capy project, and open the Command Prompt or another terminal emulator and type:
```sh
zig init-exe
```
Don't forget to press Enter after each command!

Before proceeding, you must first install the [zigmod](https://github.com/nektro/zigmod) package manager.
Then you can execute the following commands:
```sh
zigmod init
zigmod aq add 1/zenith391/capy
zigmod fetch
```
Finally, you need to follow the instructions on the [zigmod wiki](https://github.com/nektro/zigmod/blob/master/docs/commands/fetch.md#adding-depszig-to-your-buildzig) to change `build.zig`