# Get Started

This section will help you installing and being ready to use `zgt` on your computer, which is necessary before using it.

## Linux

On Linux, execute the following commands to make a project directory and initialize it with default `build.zig` and source code:
```sh
mkdir new-project && cd new-project
zig init-exe
```
You have two ways to install zgt for your project: zigmod or manually.

### Using zigmod
If you want to use the [zigmod](https://github.com/nektro/zigmod) package manager, you can execute the following commands:
```sh
zigmod init
```
Then open in any editor the newly generated `zig.mod` file and add in dev dependencies:
```yaml
dev_dependencies:
    - src: git https://github.com/zenith391/zgt
      version: commit-4cae2ea
```

And then you can run this command to fetch all dependencies:
```sh
zigmod fetch
```
Don't forget to follow the instructions on the [zigmod wiki](https://github.com/nektro/zigmod/blob/master/docs/commands/fetch.md#adding-depszig-to-your-buildzig) to change `build.zig`